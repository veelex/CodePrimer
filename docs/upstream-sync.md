# Staying in sync with upstream

CodePrimer is a remix of [CodeAssist](https://github.com/tyron12233/CodeAssist). Its value depends on
keeping up: upstream fixes compiler, dexer, indexing and build-engine bugs that this fork cannot find on
its own, and every month of drift makes the next merge worse.

## Where things stand

| | Commit | State |
| --- | --- | --- |
| Base this fork was cut from | `ee24e06` — upstream **3.34.0** (2026-10-29) | `REMIX.md` `Base:` line |
| `main` | `aa52488` — base + 9 remix commits | merge `#9` |
| Upstream `main` | `547cb38` — **3.51.2** (2026-11-29) | merged through by `#9` |
| `feature/zipcli` | base + upstream sync + ZipCLI work | 244 ahead / 9 behind `main`, unmerged |

The gap that built up between 2026-10-29 and 2026-11-29 was **754 commits**, not the 297 the first version
of this document predicted: upstream shipped 3.34.0 → 3.51.2 while `main` stood still. It was one sitting's
work — 37 conflicts, all in the areas listed below — but it is the clearest evidence for the cadence rule at
the bottom, because every one of those 37 conflicts is a conflict nobody had to resolve if the merge had
happened at 3.44.0.

## Rules that keep the merge cheap

These are already how the remix is built; the point of writing them down is that they are load-bearing,
not stylistic.

1. **Never rename internal names.** `dev.ide.*` packages, Gradle module names, the `.caproj` format, the
   plugin SPI, and the `codeassist` color-scheme id stay as upstream has them. Renaming any of them turns
   every future merge into a rename conflict across hundreds of files.
2. **Change strings, not keys.** User-visible text says Primer; `<string name="help_improve_codeassist">`
   keeps its key. Renaming keys invalidates every translation upstream adds.
3. **Keep remix edits isolated and small.** `applicationId`, `versionName`, the deep-link scheme, the
   blanked backend defaults, the `.github/workflows/apk.yml` additions. Anything bigger belongs upstream.
4. **Attribution stays.** Copyright headers, `LICENSE`, `LICENSE-EXCEPTION` are never touched.
5. **New work goes on a branch** (`feature/...`), and that branch absorbs upstream merges. `main` only
   receives: upstream syncs, and finished features.

## The merge, step by step

```sh
git remote add upstream https://github.com/tyron12233/CodeAssist.git   # once
git fetch upstream --tags
git switch -c sync/upstream-$(git describe --tags --abbrev=0 upstream/main)
git merge upstream/main                     # NOT rebase: the fork's history is public
```

Expect conflicts almost entirely in the six areas below. Each has one correct resolution — take
**upstream's** side, then re-apply the remix's line.

| Conflict area | Resolution |
| --- | --- |
| `app/ide-android/build.gradle.kts` (`applicationId`, `versionCode`, `versionName`) | Take upstream's structural changes; keep `io.github.veelex.codeprimer`, the `-cp.N` version name, and bump `versionCode` above the last release. Also above upstream's own number: an upgrade has to install over an upstream build. |
| `app/ide-android/src/main/AndroidManifest.xml` | Upstream's changes; the deep-link scheme stays `codeprimer://`. |
| `.../composeResources/values*/strings.xml` | Upstream's new strings verbatim, then re-apply the Primer wording. Fastest check: `grep -i codeassist` should only ever match **keys and comments**, never string values. |
| Any `.kt` with hardcoded "CodeAssist" (splash, toasts, notifications, `.caproj` `createdBy`, Learn content) | Upstream's code; Primer's string. |
| `SUPABASE_URL` / `JUDGE_URL` / `STORE_MEDIA_URL` / AdMob ids in the build script | Keep upstream's new parameters; keep the **blank/test defaults**. |
| `.github/workflows/apk.yml` | This file is a remix addition (upstream has no APK job). Keep ours, re-read upstream's `ci.yml` for anything new it needs. |

The `strings.xml` rename is mechanical, and worth scripting rather than doing by hand across seven locales:

```sh
for f in app/ide-ui-resources/src/commonMain/composeResources/values*/strings.xml; do
  git checkout --theirs -- "$f" && sed -i 's/CodeAssist/Primer/g' "$f" && git add -- "$f"
done
```

The substitution is safe against keys because keys are lower-case (`help_improve_codeassist`) and the
replacement matches `CodeAssist` exactly. Confirm with the `grep` above before committing.

Then:

```sh
./gradlew test                              # ~2,100 tests, all modules
./gradlew :ide-android:assembleProfile      # the variant releases actually ship
```

and install it on a device and compile one real project. A green build proves nothing here: R8 is off,
code is dexed at runtime, and the toolchain is loaded reflectively.

### Ads: upstream now fails signed releases without real ids

Since 3.51.0 the build script refuses `assembleRelease` / `bundleRelease` when the AdMob ids are still the
test ones (`-Pcodeassist.testAdsInRelease=true` overrides, for a fork with no AdMob account). The fallbacks
are all still Google **test** ids, so the "no real ids baked in" rule survives the merge untouched — but any
release job has to pass the flag. `apk.yml` only builds Profile/Debug, so CI is unaffected.

### Also check after every merge

- **Remix enforcement points still exist.** `grep -rn "io.github.veelex.codeprimer" --include=*.kts .`,
  `grep -rn "codeprimer://" --include=*.xml .` — upstream occasionally moves the places these live.
- **New user-visible strings** upstream added are translated into the Primer name.
- **Upstream's own release notes** for anything that changes the merge strategy (new modules, plugin SPI
  version bumps, Gradle/AGP upgrades that change the wrapper or the version catalog).
- **Anything AI-authored** in this fork that touches the sandbox, agent tools, signing or file ops gets a
  line-by-line read — the `feature/zipcli` branch carries such commits and has never been reviewed.

## Open after the 3.51.2 merge

Two things `#9` left unresolved, both found while merging:

1. **`KotlinSymbolsPortTest` fails** — `everyKotlinClassOnTheClasspathDecodesToTheSameSymbols` and
   `theStandardLibraryDecodesToTheSameSymbols`, both at the `extensions` assertion. One symbol differs:
   the port renders the type parameter of `PrimitiveSpreadBuilder<T>.getSize` as `null` where the real
   decoder renders `T`. Both the port and `TypeRendering.kt` are byte-identical to upstream, and upstream's
   CI at `547cb38` is green, so this looks like latent state in the port exposed by a different classpath —
   not a merge mistake. Needs a JVM to reproduce.
2. **The app name is inconsistent.** `strings.xml` says **Primer**; Kotlin literals (`WindowTitleStrip`,
   the splash) say **CodePrimer**. Neither is wrong on its own, but a merge is the wrong moment to pick.
   Decide, then apply it in one pass.

## What this fork no longer has

`app/ide-desktop`, `app/ide-ios`, `app/build-cli`, `fastlane/`, `action.yml` and three workflows were
removed (see `REMIX.md`). At merge time, take **upstream's side for the rest of the tree and drop these
paths entirely** — do not try to keep them compiling. A delete/modify conflict on those paths is the
expected outcome, not a mistake:

```sh
git rm -r --cached app/ide-desktop app/ide-ios app/build-cli fastlane action.yml 2>/dev/null
git checkout --ours settings.gradle.kts .github/workflows/ci.yml   # then re-check the includes below
```

`settings.gradle.kts` is the only file where that rule inverts: it must keep **this fork's** `include`
list (three modules shorter) while taking upstream's additions for everything else. That means new
upstream modules are **kept** unless they depend on a removed one — 3.51.2 added `:ide-embedded` and
`:ide-android-e2e`, and this fork takes both. They appear in two lists in that file (the `include` block
and the `"app" to listOf(...)` used by the core-only build); remove from both or neither is included.

## Cadence

Merge upstream **at each upstream release, within a week of it** — not when the app breaks. Before a
release of this fork, `main` must contain the newest upstream release or the release notes must say why
not:

```sh
git log --oneline main..upstream/main | wc -l     # must be 0 (or explained) before tagging
```

If a merge goes badly wrong, `git merge --abort` and do it in two steps: merge upstream into a clean
branch of the base commit first, then merge that into `main` — the remix diffs are small enough that the
second step is trivial.

## Why not just rebase the remix onto upstream?

Because the fork is public and GPL: rewriting `main` breaks every clone, every tag, and the provenance of
what was published. Nine commits on top of a merge are cheap; a force-pushed history is not.
