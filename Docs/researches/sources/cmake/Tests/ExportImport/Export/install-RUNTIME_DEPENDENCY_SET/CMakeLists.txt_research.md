# Research: sources/cmake/Tests/ExportImport/Export/install-RUNTIME_DEPENDENCY_SET/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `install-RUNTIME_DEPENDENCY_SET` by declaring targets such as dep${i}, deplib and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `set()`
- `foreach()`
- `file()`
- `add_library()`
- `endforeach()`
- `set_target_properties()`
- `target_link_libraries()`
- target `dep${i}` (shared) from `${CMAKE_CURRENT_BINARY_DIR}/dep${i}.c`
- target `deplib` (shared) from `deplib.c`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `set()`, `foreach()`, `file()`, `__declspec()`, `add_library()`with control decisions around `foreach()`, `if()`, `install()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `dep1`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/ExportImport/Export/install-RUNTIME_DEPENDENCY_SET/deplib.c`

## Risks
- Install/export checks are sensitive to platform-specific artifact naming, path layout, and generator-expression evaluation.
- The file participates in platform-specific behavior, so portability expectations must be read narrowly.

## Test/Build Signals
- Declares 2 target(s), which is the main build-time assertion surface.
- Exercises install/export behavior, indicating verification happens after generation or installation as well as compilation.
