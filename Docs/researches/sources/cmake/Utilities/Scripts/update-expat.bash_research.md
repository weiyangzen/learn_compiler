# Research: sources/cmake/Utilities/Scripts/update-expat.bash

## Purpose
This updater stages the vendored `expat` snapshot that CMake keeps under `Utilities/cmexpat`. It does not implement the full update pipeline itself; instead it declares the upstream repository, the selected revision, the path allowlist, and any project-specific reduction or normalization steps that the shared third-party updater should perform.

## Important APIs/Data Structures
- `readonly` metadata variables: `name=expat`, `subtree=Utilities/cmexpat`, `repo=https://github.com/libexpat/libexpat.git`, `tag=R_2_7_3`, `shortlog=`, and `exact_tree_match=` drive the generic updater.
- `paths` is the import allowlist. In this file it keeps 23 entry(s): `expat/lib/asciitab.h`, `expat/lib/expat.h`, `expat/lib/xmltok.h`, `expat/lib/internal.h`, `expat/lib/xmlrole.h`, `expat/lib/iasciitab.h`, `expat/lib/latin1tab.h`, `expat/lib/xmlrole.c` ....
- `extract_source()` is the local customization hook. It runs: `git_archive`; `pushd "${extractdir}/${name}-reduced"`; `fromdos expat/ConfigureChecks.cmake expat/CMakeLists.txt expat/expat_config.h.cmake`; `chmod a-x expat/ConfigureChecks.cmake expat/CMakeLists.txt expat/expat_config.h.cmake`; `mv expat/* .`; `rmdir expat`; `popd`.

## Control Flow
- The script enables `set -e`, `set -x`, and `shopt -s dotglob`, so failures abort immediately, commands are echoed, and hidden files participate in path operations.
- At startup it exports static metadata that the shared updater reads after the final `.` source line.
- When `update-third-party.bash` calls `extract_source()`, the hook first materializes the upstream tree with `git_archive`, then rewrites the reduced tree in place to match CMake’s vendoring requirements.
- The last line sources `update-third-party.bash`, handing control to the common implementation that fetches, filters, diffs, and installs the reduced subtree.

## Dependencies
- The script sources `update-third-party.bash`, so helper functions such as `git_archive`, `fromdos`, and the final import/update workflow come from that shared driver.
- It embeds upstream location metadata via `repo=https://github.com/libexpat/libexpat.git` and `tag=R_2_7_3`, plus ownership as `Expat Upstream <kwrobot@kitware.com>`.
- Git is an execution dependency because the script archives a specific upstream tree before reducing it.

## Integration Points
- The output integrates into `Utilities/cmexpat`, which is the in-repo location other CMake build files and wrapper headers consume.
- `fromdos` calls normalize line endings on selected upstream files so the reduced vendor tree is stable across checkout platforms.
- The hook also adapts layout or generated files so the imported snapshot matches the directory structure expected by CMake’s vendored build logic.

## Risks
- The script assumes the upstream tag or branch still exists and that the shared updater’s helper API remains compatible with the declared variables.
- A stale `paths` allowlist can silently omit newly required upstream sources, headers, or build metadata during a version bump.

## Test/Build Signals
- There are no explicit test commands in the script. The main signals are whether the shared updater completes successfully and whether the reduced subtree contains the expected files.
- `set -x` is useful for troubleshooting because every reduction step is echoed into the terminal or CI log.
- The declared revision `R_2_7_3` is an important reproducibility signal when comparing later vendor updates.
