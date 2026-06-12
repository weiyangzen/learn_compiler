# Research: sources/cmake/Tests/TestsWorkingDirectory/subdir/CMakeLists.txt

## Purpose
This file is the local CMake entry point for test working-directory coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `file`, `add_test`, `set_tests_properties`, `string`, `set`, `if`, `endif`.
- Key variables/properties: `_default_cwd`, `REAL_PATH`, `CMAKE_CURRENT_BINARY_DIR`, `NAME`, `COMMAND`, `PROPERTIES`, `WORKING_DIRECTORY`, `REGEX`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `file()`, then `add_test()`, then continues through `add_test()`, `set_tests_properties()`, `string()`, `add_test()`. The main branching points are 2 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: the script mostly depends on built-in CMake behavior.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- At the suite level, it contributes to test working-directory coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- CTest registration is a primary signal: the configured project is expected to build and then execute named tests.
