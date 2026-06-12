# Research: sources/cmake/Tests/SwiftOnly/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Swift-only project coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `if`, `cmake_policy`, `endif`, `set`, `project`, `elseif`, `add_subdirectory`, `add_executable`, `target_compile_definitions`.
- Key variables/properties: `Swift_NESTED_MODULE`, `CMAKE_BUILD_TYPE`, `BUILD_SHARED_LIBS`, `CMAKE_Swift_LANGUAGE_VERSION`, `CMAKE_Swift_MODULE_DIRECTORY`, `ModulePath`, `CMAKE_Swift_COMPILATION_MODE`, `VERSION`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `if()`, then continues through `cmake_policy()`, `endif()`, `if()`, `cmake_policy()`. The main branching points are 11 `if()` blocks, 1 `function()` block.

## Dependencies
- Local file dependencies visible from the same subset: the script mostly depends on built-in CMake behavior.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- At the suite level, it contributes to Swift-only project coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.
- The scenario is also gated by optional toolchains or platform SDKs, so portability is lower than for plain C/C++ tests.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
