# Research: sources/cmake/Utilities/Scripts/update-pdcurses.bash

## Purpose
This updater stages the vendored `PDCurses` snapshot that CMake keeps under `Utilities/cmpdcurses`. It does not implement the full update pipeline itself; instead it declares the upstream repository, the selected revision, the path allowlist, and any project-specific reduction or normalization steps that the shared third-party updater should perform.

## Important APIs/Data Structures
- `readonly` metadata variables: `name=PDCurses`, `subtree=Utilities/cmpdcurses`, `repo=https://github.com/wmcbrine/PDCurses.git`, `tag=f1cd4f4569451a5028ddf3d3c202f0ad6b1ae446`, `shortlog=`, and `exact_tree_match=` drive the generic updater.
- `paths` is the import allowlist. In this file it keeps 9 entry(s): `README.md`, `*.h`, `common/acs437.h`, `common/acsuni.h`, `pdcurses/README.md`, `pdcurses/*.c`, `wincon/README.md`, `wincon/*.c` ....
- `extract_source()` is the local customization hook. It runs: `git_archive`; `pushd "${extractdir}/${name}-reduced"`; `echo "* -whitespace" > .gitattributes`; `popd`.

## Control Flow
- The script enables `set -e`, `set -x`, and `shopt -s dotglob`, so failures abort immediately, commands are echoed, and hidden files participate in path operations.
- At startup it exports static metadata that the shared updater reads after the final `.` source line.
- When `update-third-party.bash` calls `extract_source()`, the hook first materializes the upstream tree with `git_archive`, then rewrites the reduced tree in place to match CMake’s vendoring requirements.
- The last line sources `update-third-party.bash`, handing control to the common implementation that fetches, filters, diffs, and installs the reduced subtree.

## Dependencies
- The script sources `update-third-party.bash`, so helper functions such as `git_archive`, `fromdos`, and the final import/update workflow come from that shared driver.
- It embeds upstream location metadata via `repo=https://github.com/wmcbrine/PDCurses.git` and `tag=f1cd4f4569451a5028ddf3d3c202f0ad6b1ae446`, plus ownership as `PDCurses Upstream <kwrobot@kitware.com>`.
- Git is an execution dependency because the script archives a specific upstream tree before reducing it.

## Integration Points
- The output integrates into `Utilities/cmpdcurses`, which is the in-repo location other CMake build files and wrapper headers consume.
- Most local normalization is whitespace-related: writing `.gitattributes` with `* -whitespace` prevents downstream Git whitespace checks from treating imported upstream formatting as project style violations.

## Risks
- The script assumes the upstream tag or branch still exists and that the shared updater’s helper API remains compatible with the declared variables.
- A stale `paths` allowlist can silently omit newly required upstream sources, headers, or build metadata during a version bump.

## Test/Build Signals
- There are no explicit test commands in the script. The main signals are whether the shared updater completes successfully and whether the reduced subtree contains the expected files.
- `set -x` is useful for troubleshooting because every reduction step is echoed into the terminal or CI log.
- The declared revision `f1cd4f4569451a5028ddf3d3c202f0ad6b1ae446` is an important reproducibility signal when comparing later vendor updates.
