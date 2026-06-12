# Research: sources/cmake/Modules/Internal/CMakeInspectOBJCXXLinker.cmake

## Purpose
This module writes the persisted Objective-C++ compiler metadata file after linker/compiler inspection.

## Important APIs/Data Structures
- `configure_file` from `CMakeOBJCXXCompiler.cmake.in` to `CMakeOBJCXXCompiler.cmake`.

## Control Flow
Single-step template generation from already-detected Objective-C++ variables.

## Dependencies
- Requires Objective-C++ detection state and the root template file.

## Integration Points
- Saves Objective-C++ compiler/linker metadata for later configure reuse.

## Risks
- Silent dependence on upstream variables; no local completeness checks.

## Test/Build Signals
- Success rewrites `CMakeOBJCXXCompiler.cmake`.
