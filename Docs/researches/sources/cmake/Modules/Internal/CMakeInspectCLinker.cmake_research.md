# Research: sources/cmake/Modules/Internal/CMakeInspectCLinker.cmake

## Purpose
This module regenerates the stored C compiler information file after linker/compiler inspection.

## Important APIs/Data Structures
- `configure_file(${CMAKE_ROOT}/Modules/CMakeCCompiler.cmake.in ${CMAKE_PLATFORM_INFO_DIR}/CMakeCCompiler.cmake @ONLY)`.

## Control Flow
There is a single configure step that expands the C compiler template into the platform-info directory using already-populated variables.

## Dependencies
- Requires `CMAKE_ROOT`, `CMAKE_PLATFORM_INFO_DIR`, and prior C compiler/linker detection results.

## Integration Points
- Part of CMake’s post-inspection persistence layer for the C language.

## Risks
- Missing upstream variables produce incomplete generated metadata but this file performs no local checks.

## Test/Build Signals
- Success rewrites `CMakeCCompiler.cmake` under `CMAKE_PLATFORM_INFO_DIR`.
