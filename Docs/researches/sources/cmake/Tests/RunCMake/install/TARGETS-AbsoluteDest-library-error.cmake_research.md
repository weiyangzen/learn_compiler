# Research: sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-library-error.cmake

## Purpose
- This script defines one installation-rule regression case. It exists to verify how `install()` subcommands validate arguments, generate install scripts, or lay out files under an install prefix.
- Most logic is declarative, because the observable behavior is later checked by companion `-check.cmake`, `-stderr.txt`, or `-result.txt` fixtures.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `enable_language()`, `add_library()`, `cmake_diagnostic()`, `install()`.
- Notable variables or symbolic tokens present in the file: `MODULE`, `SET`, `CMD_INSTALL_ABSOLUTE_DESTINATION`, `SEND_ERROR`, `TARGETS`, `LIBRARY`, `DESTINATION`.

## Control Flow
- The script is mostly declarative and relies on command evaluation order from top to bottom.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/install` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-archive-error-result.txt`, `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-archive-error-stderr.txt`, `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-archive-error.cmake`, `sources/cmake/Tests/RunCMake/install/TARGETS-AbsoluteDest-error-result.txt`.

## Integration Points
- The main integration point is the `RunCMake/install` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with configure/build/install phases; later check scripts validate the installed tree or generated install script side effects.

## Risks
- Install tests can fail for reasons unrelated to the local script, such as generator-specific install script generation, filesystem permissions, or platform RPATH behavior.

## Test/Build Signals
- This artifact contributes to `RunCMake/install` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `enable_language()`, `add_library()`, `cmake_diagnostic()`, `install()` indicates whether the file contributes at configure time, script time, or post-build verification time.
