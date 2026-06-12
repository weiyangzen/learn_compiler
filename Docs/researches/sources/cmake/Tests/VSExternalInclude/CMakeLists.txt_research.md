# Research: sources/cmake/Tests/VSExternalInclude/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Visual Studio external include coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `set`, `make_directory`, `execute_process`, `message`, `include_external_msproject`, `include_directories`, `add_executable`, `add_dependencies`.
- Key variables/properties: `LIB1_BINARY_DIR`, `LIB2_BINARY_DIR`, `SOURCES`, `VERSION`, `COMMAND`, `CMAKE_COMMAND`, `CMAKE_GENERATOR`, `CMAKE_GENERATOR_PLATFORM`.
- Referenced sibling fixtures: `main.cpp`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `set()`, `make_directory()`, `set()`, `make_directory()`.

## Dependencies
- Local file dependencies visible from the same subset: `main.cpp`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `main.cpp`.
- At the suite level, it contributes to Visual Studio external include coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
