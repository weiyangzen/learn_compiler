# Research: sources/gcc/libcody/cmake/libcody-config-ix.cmake

## Purpose
This CMake helper centralizes compiler flag probing and warning-policy setup for libcody. It conditionally adds flags for exception disabling, stack protection, thread-safe statics, and warning suppression based on compiler capability checks.

## Important APIs/Data Structures
- CMake probe modules: `CheckCXXCompilerFlag`, `CheckFunctionExists`, `CheckIncludeFile`, `TestBigEndian`, and related includes.
- Feature-test variables:
  - `LIBCODY_CXX_HAS_STDLIB_FLAG`
  - `LIBCODY_HAS_NOENFORCE`
  - `LIBCODY_HAS_NOSTACKPROT`
  - `LIBCODY_HAS_NOTHREADSAFESTATICS`
  - `LIBCODY_CXX_W_GZVMA`
- Output: appended `CMAKE_CXX_FLAGS`.

## Control Flow
1. Loads standard CMake check modules.
2. Probes compiler support for several optional flags.
3. If exceptions are disabled, appends `-fno-exceptions -fno-rtti` and optionally `-fno-enforce-eh-specs`.
4. Appends optional hardening or ABI-affecting flags only when supported.
5. Adds libcody’s baseline warning set and selected suppressions.

## Dependencies
- Included from `CMakeLists.txt`.
- Depends on CMake’s check modules and compiler test compilation.
- Behavior depends on the `CODY_WITHEXCEPTIONS` option set by the top-level file.

## Integration Points
- Shapes the actual compiler command line for all libcody CMake builds.
- Influences exception/RTTI assumptions that library sources must obey.
- Encapsulates compiler portability policy separately from the source list and install logic.

## Risks
- Appending directly to `CMAKE_CXX_FLAGS` makes the settings global within the project scope rather than target-local.
- Feature probes can be toolchain-specific; cross-compiling or unusual compilers may produce surprising flag combinations.
- The warning set may need maintenance as compilers evolve.

## Test/Build Signals
- Build signal: visible in CMake configure logs through compiler-flag test outcomes.
- Configuration regressions often surface here as unsupported-flag build failures or missing warning suppressions.
- Exception-disabled builds are especially tied to the logic in this helper.
