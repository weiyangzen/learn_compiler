# Research: sources/cmake/Modules/Internal/CMakeInspectSwiftLinker.cmake

## Purpose
This module persists Swift compiler/linker detection results by generating the stored Swift compiler metadata file.

## Important APIs/Data Structures
- Template expansion from `CMakeSwiftCompiler.cmake.in` to `CMakeSwiftCompiler.cmake`.

## Control Flow
It performs one `configure_file` call based on previously detected Swift variables.

## Dependencies
- Depends on prior Swift language detection and the Swift compiler template.

## Integration Points
- Used by CMake’s language persistence machinery for Swift.

## Risks
- Missing or stale upstream variables propagate directly into the generated file.

## Test/Build Signals
- Success writes `CMakeSwiftCompiler.cmake`.
