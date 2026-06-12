# Research: sources/cmake/Tests/RunCMake/CMakePackage/apple-export-ios-simulator-common.cmake

## Purpose
This CMake script implements the `apple-export-ios-simulator-common` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`include`, `if`, `set`, `list`, `generate_apple_architecture_selection_file`, `install`, `endif`), locally defined helper entry points (no locally defined functions/macros), and the scenario state carried in variables such as `IOS_SIMULATOR_SELECT_FILES`. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it gates behavior behind 1 conditional block(s); it materializes observable state through 1 install rule(s).

## Dependencies
Dependencies are limited to the listed subset and center on included modules `apple-export-common.cmake`; same-scenario fixtures `apple-common.cmake`, `apple-export-common.cmake`, `apple-import-common.cmake`, `RunCMakeTest.cmake`, `CMakeLists.txt`.

## Integration Points
Integration points are the `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/CMakePackage` harness and the mirrored golden files for the same scenario.

## Risks
Risks include conditioned behavior can silently reduce coverage on unsupported platforms or generators; helper includes centralize behavior, so a shared helper change can invalidate many sibling scenarios at once; Apple SDK, architecture, and Xcode version assumptions make the scenario especially host-sensitive.

## Test/Build Signals
## Test/build signals
install rules show the file expects install-tree side effects; paired golden outputs define the expected result surface: `CMakeLists.txt`.
