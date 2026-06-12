# Research: sources/cmake/Tests/TryCompile/Inner/CMakeLists.txt

## Purpose
This file is the local CMake entry point for top-level `TryCompile` coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `try_compile`, `if`, `message`, `endif`, `add_library`, `add_executable`, `target_link_libraries`.
- Key variables/properties: `VERSION`, `SHOULD_PASS`, `OUTPUT_VARIABLE`, `TRY_OUT`, `NOT`, `FATAL_ERROR`.
- Referenced sibling fixtures: `innerexe.c`, `innerlib.c`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `try_compile()`, `if()`, `message()`, `endif()`. The main branching points are 1 `if()` block.

## Dependencies
- Local file dependencies visible from the same subset: `innerexe.c`, `innerlib.c`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `innerexe.c`, `innerlib.c`.
- At the suite level, it contributes to top-level `TryCompile` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
- Generation/build success is a key signal because the file declares concrete targets and target properties.
