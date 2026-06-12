# Research: sources/cmake/Modules/Internal/CMakeInspectCXXLinker.cmake

## Purpose
This module regenerates the stored C++ compiler information file after inspection.

## Important APIs/Data Structures
- Uses `configure_file` with `CMakeCXXCompiler.cmake.in` and `CMakeCXXCompiler.cmake`.

## Control Flow
Single-step template expansion based on already-detected compiler/linker variables.

## Dependencies
- Requires populated C++ detection variables, `CMAKE_ROOT`, and `CMAKE_PLATFORM_INFO_DIR`.

## Integration Points
- Persists C++ compiler/linker configuration across CMake runs.

## Risks
- Any missing upstream variable silently affects generated output quality.

## Test/Build Signals
- Success rewrites `CMakeCXXCompiler.cmake`.
