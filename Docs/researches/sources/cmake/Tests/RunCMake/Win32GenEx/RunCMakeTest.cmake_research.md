# Research: sources/cmake/Tests/RunCMake/Win32GenEx/RunCMakeTest.cmake

## Purpose
Driver for a generator-expression regression test around the `WIN32_EXECUTABLE` target property. It ensures both Debug and Release builds are exercised, with separate logic for single-config and multi-config generators.

## Important APIs/Data Structures
Uses `include(RunCMake)`, `RunCMake_GENERATOR_IS_MULTI_CONFIG`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`, `run_cmake`, and `run_cmake_command`.

## Control Flow
If the generator is multi-config, the script configures once and builds Debug and Release from the same tree. Otherwise it configures two separate trees by setting `CMAKE_BUILD_TYPE` to `Debug` and `Release` before invoking the common scenario.

## Dependencies
Depends on the shared RunCMake harness and the local `Win32GenEx*.cmake` scenario files.

## Integration Points
The build commands compile `main.c`, whose entry point switches based on the target properties configured by `Win32GenEx.cmake`.

## Risks
This test assumes generator-specific configuration semantics. Regressions may only appear on one class of generator, so the split control flow is important.

## Test/Build Signals
Successful builds in both configurations imply that the generator expression correctly toggled `WIN32_EXECUTABLE` and the corresponding compile definition.
