# Research: sources/cmake/Tests/SourceGroups/CMakeLists.txt

## Purpose
This file is the local CMake entry point for IDE source-group coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `source_group`, `set`, `add_executable`, `add_subdirectory`.
- Key variables/properties: `root`, `tree_files_without_prefix`, `tree_files_with_prefix`, `tree_files_with_empty_prefix`, `tree_files_which_are_actually_directories`, `VERSION`, `FILES`, `CMAKE_CURRENT_SOURCE_DIR`.
- Referenced sibling fixtures: `README.txt`, `bar.c`, `baz.c`, `foo.c`, `main.c`, `nested.c`, `tree_empty_prefix_bar.c`, `tree_empty_prefix_foo.c`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `source_group()`, `source_group()`, `source_group()`, `source_group()`.

## Dependencies
- Local file dependencies visible from the same subset: `README.txt`, `bar.c`, `baz.c`, `foo.c`, `main.c`, `nested.c`, `tree_empty_prefix_bar.c`, `tree_empty_prefix_foo.c`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `README.txt`, `bar.c`, `baz.c`, `foo.c`, `main.c`, `nested.c`.
- At the suite level, it contributes to IDE source-group coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
