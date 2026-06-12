# Research: sources/cmake/Tests/ExportImport/Export/Interface/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Interface` by declaring targets such as headeronly, headergen, pch_iface, sharedlib and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `set()`
- `add_library()`
- `set_property()`
- `add_custom_command()`
- `include()`
- `target_link_libraries()`
- `install()`
- target `headeronly` (interface)
- target `headergen` (interface) from `headergen/headergen.h`
- target `pch_iface` (interface)

## Control Flow
Configuration proceeds through `set()`, `add_library()`, `set_property()`, `add_custom_command()`, `target_precompile_headers()`, `include()`with control decisions around `add_custom_command()`, `install()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `sharedlib`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/ExportImport/Export/Interface/headeronly/headeronly.h`
- Touches sibling `sources/cmake/Tests/ExportImport/Export/Interface/pch/pch.h`

## Risks
- Install/export checks are sensitive to platform-specific artifact naming, path layout, and generator-expression evaluation.
- The file participates in platform-specific behavior, so portability expectations must be read narrowly.

## Test/Build Signals
- Declares 9 target(s), which is the main build-time assertion surface.
- Exercises install/export behavior, indicating verification happens after generation or installation as well as compilation.
