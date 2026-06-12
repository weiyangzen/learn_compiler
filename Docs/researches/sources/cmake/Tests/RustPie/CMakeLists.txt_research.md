# Research: sources/cmake/Tests/RustPie/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Rust PIE / PIC behavior coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `set`, `function`, `add_library`, `add_executable`, `target_link_libraries`, `endfunction`, `project`, `add_subdirectory`, `file`.
- Key variables/properties: `CMAKE_EXPERIMENTAL_RUST`, `VERSION`, `PREFIX`, `STATIC`, `SHARED`, `OBJECT`, `PRIVATE`, `LANGUAGES`.
- Referenced sibling fixtures: `main.rs`, `object.rs`, `runner.rs`, `shared.rs`, `static.rs`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `set()`, then continues through `function()`, `add_library()`, `add_library()`, `add_library()`. The main branching points are 1 `function()` block.

## Dependencies
- Local file dependencies visible from the same subset: `main.rs`, `object.rs`, `runner.rs`, `shared.rs`, `static.rs`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `main.rs`, `object.rs`, `runner.rs`, `shared.rs`, `static.rs`.
- At the suite level, it contributes to Rust PIE / PIC behavior coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.
- The scenario is also gated by optional toolchains or platform SDKs, so portability is lower than for plain C/C++ tests.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
