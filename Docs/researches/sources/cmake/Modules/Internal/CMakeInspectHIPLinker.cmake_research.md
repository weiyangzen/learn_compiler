# Research: sources/cmake/Modules/Internal/CMakeInspectHIPLinker.cmake

## Purpose
This module persists HIP compiler/linker detection results into the platform-info directory.

## Important APIs/Data Structures
- Template expansion: `CMakeHIPCompiler.cmake.in` to `CMakeHIPCompiler.cmake`.

## Control Flow
The file performs one `configure_file` call using already-populated HIP variables.

## Dependencies
- Requires completed HIP detection and the compiler template under `CMAKE_ROOT/Modules`.

## Integration Points
- Supports future configure reruns by storing HIP compiler metadata.

## Risks
- Incomplete upstream HIP detection will only show indirectly in the generated file.

## Test/Build Signals
- Success rewrites `CMakeHIPCompiler.cmake`.
