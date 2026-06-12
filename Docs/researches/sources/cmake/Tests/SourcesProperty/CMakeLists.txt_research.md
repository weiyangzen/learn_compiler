# Research: sources/cmake/Tests/SourcesProperty/CMakeLists.txt

## Purpose
This file is the local CMake entry point for target `SOURCES` property coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `add_library`, `set_property`, `add_executable`, `target_link_libraries`.
- Key variables/properties: `VERSION`, `INTERFACE`, `TARGET`, `PROPERTY`, `INTERFACE_SOURCES`, `CMAKE_CURRENT_SOURCE_DIR`, `APPEND`, `SOURCES`.
- Referenced sibling fixtures: `iface.cpp`, `main.cpp`, `prop.cpp`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `add_library()`, `set_property()`, `add_executable()`, `target_link_libraries()`.

## Dependencies
- Local file dependencies visible from the same subset: `iface.cpp`, `main.cpp`, `prop.cpp`, `iface.h`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `iface.cpp`, `iface.h`, `main.cpp`, `prop.cpp`.
- At the suite level, it contributes to target `SOURCES` property coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
