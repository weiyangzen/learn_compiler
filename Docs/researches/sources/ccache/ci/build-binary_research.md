# Research: sources/ccache/ci/build-binary

## Purpose
This script builds a stripped release binary install tree suitable for packaging or later release assembly on non-Darwin platforms.

## Important APIs/Data Structures
- Inputs: optional `CMAKE_PARAMS`.
- Key CMake defines: `CMAKE_BUILD_TYPE=Release`, `DEPS=DOWNLOAD`, `ENABLE_TESTING=OFF`.
- External tools: `cmake`, `find`, `mv`, `ls`.

## Control Flow
It configures a `build` directory in release mode, builds it, installs into a staging `install` directory with `--strip`, then flattens any `ccache*` files found under `install` into the top of that staging directory and lists the result.

## Dependencies
It depends on install rules being complete and on downloadable dependencies being permitted. The `find ... -exec mv` step assumes the installed files can be flattened without name collisions.

## Integration Points
- Feeds release assembly in `ci/prepare-release`.
- Relies on CMake install directory logic and packaging-related generated files from the `cmake/` modules.

## Risks
The flattening step is intentionally blunt and could mask future layout changes or duplicate filenames. Because testing is disabled, this script only validates build/install mechanics, not runtime correctness.

## Test/Build Signals
The signal is a successful release configure/build/install cycle and a plausible staged artifact list under `install/`.
