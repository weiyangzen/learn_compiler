# Research: sources/cmake/Utilities/Scripts/update-liblzma.bash

## Purpose
This updater stages the vendored `liblzma` snapshot that CMake keeps under `Utilities/cmliblzma`. It does not implement the full update pipeline itself; instead it declares the upstream repository, the selected revision, the path allowlist, and any project-specific reduction or normalization steps that the shared third-party updater should perform.

## Important APIs/Data Structures
- `readonly` metadata variables: `name=liblzma`, `subtree=Utilities/cmliblzma`, `repo=https://git.tukaani.org/xz.git`, `tag=v5.6.3`, `shortlog=`, and `exact_tree_match=` drive the generic updater.
- `paths` is the import allowlist. In this file it keeps 10 entry(s): `COPYING`, `src/common/common_w32res.rc`, `src/common/mythread.h`, `src/common/sysdefs.h`, `src/common/tuklib_common.h`, `src/common/tuklib_config.h`, `src/common/tuklib_cpucores.c`, `src/common/tuklib_cpucores.h` ....
- `extract_source()` is the local customization hook. It runs: `git_archive`; `pushd "${extractdir}/${name}-reduced"`; `mv src/common .`; `mv src/liblzma .`; `rmdir src`; `rm liblzma/Makefile.*`; `rm liblzma/*/Makefile.*`; `rm liblzma/liblzma.map`; `rm liblzma/validate_map.sh`; `echo "* -whitespace" > .gitattributes`; `popd`.

## Control Flow
- The script enables `set -e`, `set -x`, and `shopt -s dotglob`, so failures abort immediately, commands are echoed, and hidden files participate in path operations.
- At startup it exports static metadata that the shared updater reads after the final `.` source line.
- When `update-third-party.bash` calls `extract_source()`, the hook first materializes the upstream tree with `git_archive`, then rewrites the reduced tree in place to match CMake’s vendoring requirements.
- The last line sources `update-third-party.bash`, handing control to the common implementation that fetches, filters, diffs, and installs the reduced subtree.

## Dependencies
- The script sources `update-third-party.bash`, so helper functions such as `git_archive`, `fromdos`, and the final import/update workflow come from that shared driver.
- It embeds upstream location metadata via `repo=https://git.tukaani.org/xz.git` and `tag=v5.6.3`, plus ownership as `liblzma upstream <xz-devel@tukaani.org>`.
- Git is an execution dependency because the script archives a specific upstream tree before reducing it.

## Integration Points
- The output integrates into `Utilities/cmliblzma`, which is the in-repo location other CMake build files and wrapper headers consume.
- Most local normalization is whitespace-related: writing `.gitattributes` with `* -whitespace` prevents downstream Git whitespace checks from treating imported upstream formatting as project style violations.
- The hook also adapts layout or generated files so the imported snapshot matches the directory structure expected by CMake’s vendored build logic.

## Risks
- The script assumes the upstream tag or branch still exists and that the shared updater’s helper API remains compatible with the declared variables.
- A stale `paths` allowlist can silently omit newly required upstream sources, headers, or build metadata during a version bump.

## Test/Build Signals
- There are no explicit test commands in the script. The main signals are whether the shared updater completes successfully and whether the reduced subtree contains the expected files.
- `set -x` is useful for troubleshooting because every reduction step is echoed into the terminal or CI log.
- The declared revision `v5.6.3` is an important reproducibility signal when comparing later vendor updates.
