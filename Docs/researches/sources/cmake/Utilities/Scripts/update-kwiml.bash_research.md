# Research: sources/cmake/Utilities/Scripts/update-kwiml.bash

## Purpose
This updater stages the vendored `KWIML` snapshot that CMake keeps under `Utilities/KWIML`. It does not implement the full update pipeline itself; instead it declares the upstream repository, the selected revision, the path allowlist, and any project-specific reduction or normalization steps that the shared third-party updater should perform.

## Important APIs/Data Structures
- `readonly` metadata variables: `name=KWIML`, `subtree=Utilities/KWIML`, `repo=https://gitlab.kitware.com/utils/kwiml.git`, `tag=master`, `shortlog=`, and `exact_tree_match=` drive the generic updater.
- `extract_source()` is the local customization hook. It runs: `git_archive`; `pushd "${extractdir}/${name}-reduced"`; `cp src/version.h.in include/kwiml/version.h`; `sed -i 's/@KWIML_VERSION@/1.0.0/;s/@KWIML_VERSION_DECIMAL@/1000000/' include/kwiml/version.h`; `popd`.

## Control Flow
- The script enables `set -e`, `set -x`, and `shopt -s dotglob`, so failures abort immediately, commands are echoed, and hidden files participate in path operations.
- At startup it exports static metadata that the shared updater reads after the final `.` source line.
- When `update-third-party.bash` calls `extract_source()`, the hook first materializes the upstream tree with `git_archive`, then rewrites the reduced tree in place to match CMake’s vendoring requirements.
- The last line sources `update-third-party.bash`, handing control to the common implementation that fetches, filters, diffs, and installs the reduced subtree.

## Dependencies
- The script sources `update-third-party.bash`, so helper functions such as `git_archive`, `fromdos`, and the final import/update workflow come from that shared driver.
- It embeds upstream location metadata via `repo=https://gitlab.kitware.com/utils/kwiml.git` and `tag=master`, plus ownership as `KWIML Upstream <kwrobot@kitware.com>`.
- Git is an execution dependency because the script archives a specific upstream tree before reducing it.

## Integration Points
- The output integrates into `Utilities/KWIML`, which is the in-repo location other CMake build files and wrapper headers consume.
- The hook also adapts layout or generated files so the imported snapshot matches the directory structure expected by CMake’s vendored build logic.

## Risks
- The script assumes the upstream tag or branch still exists and that the shared updater’s helper API remains compatible with the declared variables.
- Using a moving upstream ref instead of an immutable release tag makes rebuilds less reproducible and increases the chance of accidental content changes.

## Test/Build Signals
- There are no explicit test commands in the script. The main signals are whether the shared updater completes successfully and whether the reduced subtree contains the expected files.
- `set -x` is useful for troubleshooting because every reduction step is echoed into the terminal or CI log.
- The declared revision `master` is an important reproducibility signal when comparing later vendor updates.
