# Research: sources/cmake/Tests/RunCMake/install/CMP0087-NEW/CMakeLists.txt

## Purpose
- This `CMakeLists.txt` file anchors the `RunCMake/install` test directory so CMake can include or execute the listed scenario scripts under a configured build tree.
- In this test corpus, directory-level `CMakeLists.txt` files usually provide the minimal project context needed for `include()`-driven or script-driven checks.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `cmake_policy()`, `add_library()`, `install()`, `message()`.
- Notable variables or symbolic tokens present in the file: `VERSION`, `SET`, `CMP0087`, `NEW`, `INTERFACE`, `CODE`, `STATUS`, `TARGET_PROPERTY`, `NAME`.

## Control Flow
- Control flow is driven by diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/install` subtree and therefore depends on the shared RunCMake testing conventions for that suite.

## Integration Points
- The main integration point is the `RunCMake/install` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with configure/build/install phases; later check scripts validate the installed tree or generated install script side effects.

## Risks
- Install tests can fail for reasons unrelated to the local script, such as generator-specific install script generation, filesystem permissions, or platform RPATH behavior.

## Test/Build Signals
- This artifact contributes to `RunCMake/install` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `cmake_policy()`, `add_library()`, `install()`, `message()` indicates whether the file contributes at configure time, script time, or post-build verification time.
