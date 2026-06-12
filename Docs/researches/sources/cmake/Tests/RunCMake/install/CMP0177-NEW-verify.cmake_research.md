# Research: sources/cmake/Tests/RunCMake/install/CMP0177-NEW-verify.cmake

## Purpose
- This script is a focused `find_package()` regression test. It drives one scenario and then asserts whether discovery, version parsing, or diagnostics behave as intended.
- The file is intentionally small because the behavioral signal comes from the command invocation and follow-up checks rather than from reusable library code.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `enable_language()`, `find_package()`.
- Notable variables or symbolic tokens present in the file: `REQUIRED`.

## Control Flow
- Control flow is driven by a `find_package()` call followed by result validation.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/install` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/install/CMP0177-NEW-all-check.cmake`, `sources/cmake/Tests/RunCMake/install/CMP0177-NEW.cmake`, `sources/cmake/Tests/RunCMake/install/CMP0177-OLD-verify-result.txt`, `sources/cmake/Tests/RunCMake/install/CMP0177-OLD-verify-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/install` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with configure/build/install phases; later check scripts validate the installed tree or generated install script side effects.

## Risks
- Install tests can fail for reasons unrelated to the local script, such as generator-specific install script generation, filesystem permissions, or platform RPATH behavior.

## Test/Build Signals
- This artifact contributes to `RunCMake/install` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `enable_language()`, `find_package()` indicates whether the file contributes at configure time, script time, or post-build verification time.
