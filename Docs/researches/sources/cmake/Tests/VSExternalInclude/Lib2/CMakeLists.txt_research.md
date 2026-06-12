# Research: sources/cmake/Tests/VSExternalInclude/Lib2/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Visual Studio external include coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `set`, `project`, `include_directories`, `add_library`.
- Key variables/properties: `CMAKE_SUPPRESS_REGENERATION`, `SOURCES`, `VERSION`, `VSEXTERNAL_LIB2`, `VSEXTERNAL_LIB2_SOURCE_DIR`.
- Referenced sibling fixtures: `lib2.cpp`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `set()`, then continues through `project()`, `include_directories()`, `set()`, `add_library()`.

## Dependencies
- Local file dependencies visible from the same subset: `lib2.cpp`, `lib2.h`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `lib2.cpp`, `lib2.h`.
- At the suite level, it contributes to Visual Studio external include coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
