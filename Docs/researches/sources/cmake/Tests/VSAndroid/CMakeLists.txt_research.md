# Research: sources/cmake/Tests/VSAndroid/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Visual Studio Android generator coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `set`, `source_group`, `add_library`, `add_executable`, `target_include_directories`, `target_link_libraries`, `set_property`, `set_target_properties`.
- Key variables/properties: `CMAKE_ANDROID_ARCH`, `CMAKE_ANDROID_STL_TYPE`, `CMAKE_ANDROID_API_MIN`, `CMAKE_ANDROID_API`, `CMAKE_ANDROID_GUI`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`.
- Referenced sibling fixtures: `proguard-android.txt`.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `set()`, `set()`, `set()`, `set()`.

## Dependencies
- Local file dependencies visible from the same subset: `proguard-android.txt`.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- Closest same-subset handoff points: `proguard-android.txt`.
- At the suite level, it contributes to Visual Studio Android generator coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.
- The scenario is also gated by optional toolchains or platform SDKs, so portability is lower than for plain C/C++ tests.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
