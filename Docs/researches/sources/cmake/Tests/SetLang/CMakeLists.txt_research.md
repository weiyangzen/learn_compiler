# Research: sources/cmake/Tests/SetLang/CMakeLists.txt

## Purpose
This file is the local CMake entry point for language-selection coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `if`, `cmake_policy`, `endif`, `project`, `set`, `add_library`, `add_executable`, `set_source_files_properties`, `target_link_libraries`.
- Key variables/properties: `CMAKE_VERBOSE_MAKEFILE`, `VERSION`, `POLICY`, `CMP0129`, `SET`, `NEW`, `PROPERTIES`, `LANGUAGE`.
- Referenced sibling fixtures: `bar.c`, `foo.c`, `stay_c.c`, `stay_cxx.cxx`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `if()`, then continues through `cmake_policy()`, `endif()`, `project()`, `set()`. The main branching points are 3 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: `bar.c`, `foo.c`, `stay_c.c`, `stay_cxx.cxx`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `bar.c`, `foo.c`, `stay_c.c`, `stay_cxx.cxx`.
- At the suite level, it contributes to language-selection coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
