# Research: sources/cmake/Tests/SharedLibraryArchive/CMakeLists.txt

## Purpose
This file is the local CMake entry point for shared-library-archive coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `set`, `add_library`, `get_property`, `if`, `message`, `endif`, `add_custom_command`, `add_executable`.
- Key variables/properties: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `VERSION`, `SHARED`, `TARGET`, `PROPERTY`, `AIX_SHARED_LIBRARY_ARCHIVE`, `NOT`, `FATAL_ERROR`.
- Referenced sibling fixtures: `nosla-check.cmake`, `sla-check.cmake`, `sla.c`, `use_sla.c`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `set()`, `add_library()`, `get_property()`, `if()`. The main branching points are 6 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: `nosla-check.cmake`, `sla-check.cmake`, `sla.c`, `use_sla.c`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `nosla-check.cmake`, `sla-check.cmake`, `sla.c`, `use_sla.c`.
- At the suite level, it contributes to shared-library-archive coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
