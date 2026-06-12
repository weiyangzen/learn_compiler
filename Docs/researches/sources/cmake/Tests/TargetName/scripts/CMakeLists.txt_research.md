# Research: sources/cmake/Tests/TargetName/scripts/CMakeLists.txt

## Purpose
This file is the local CMake entry point for target-name and script-target coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `if`, `add_custom_command`, `add_custom_target`, `endif`.
- Key variables/properties: `NOT`, `CMAKE_BINARY_DIR`, `STREQUAL`, `CMAKE_SOURCE_DIR`, `OUTPUT`, `CMAKE_CURRENT_BINARY_DIR`, `COMMAND`, `CMAKE_COMMAND`.
- Referenced sibling fixtures: `hello_world`.

## Control Flow
Execution is top-down: it starts with `if()`, then `add_custom_command()`, then continues through `add_custom_target()`, `endif()`. The main branching points are 1 `if()` block.

## Dependencies
- Local file dependencies visible from the same subset: `hello_world`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `hello_world`.
- At the suite level, it contributes to target-name and script-target coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
