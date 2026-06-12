# Research: sources/cmake/Tests/RustMix/CMakeLists.txt

## Purpose
This file is the local CMake entry point for mixed Rust/C/C++ target coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `set`, `project`, `add_library`, `add_executable`, `target_link_libraries`.
- Key variables/properties: `CMAKE_EXPERIMENTAL_RUST`, `VERSION`, `LANGUAGES`, `CXX`, `STATIC`, `SHARED`, `OBJECT`.
- Referenced sibling fixtures: `c_obj.c`, `c_shared.c`, `c_static.c`, `cpp_shared.cpp`, `main.rs`, `rs_cdylib.rs`, `rs_rlib.rs`, `rs_staticlib.rs`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `set()`, then continues through `project()`, `add_library()`, `add_library()`, `add_library()`.

## Dependencies
- Local file dependencies visible from the same subset: `c_obj.c`, `c_shared.c`, `c_static.c`, `cpp_shared.cpp`, `main.rs`, `rs_cdylib.rs`, `rs_rlib.rs`, `rs_staticlib.rs`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `c_obj.c`, `c_shared.c`, `c_static.c`, `cpp_shared.cpp`, `main.rs`, `rs_cdylib.rs`.
- At the suite level, it contributes to mixed Rust/C/C++ target coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.
- The scenario is also gated by optional toolchains or platform SDKs, so portability is lower than for plain C/C++ tests.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
