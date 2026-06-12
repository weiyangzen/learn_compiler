# Research: sources/cmake/Modules/Internal/CMakeInspectOBJCLinker.cmake

## Purpose
This module regenerates the stored Objective-C compiler metadata after inspection.

## Important APIs/Data Structures
- Configures `CMakeOBJCCompiler.cmake.in` into `CMakeOBJCCompiler.cmake`.

## Control Flow
Single template-expansion step using already-known Objective-C variables.

## Dependencies
- Depends on prior Objective-C detection and the corresponding template.

## Integration Points
- Persists Objective-C compiler/linker state across runs.

## Risks
- No local validation of the populated variables.

## Test/Build Signals
- Success writes `CMakeOBJCCompiler.cmake`.
