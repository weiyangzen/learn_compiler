# Research: sources/cmake/Tests/FortranModules/Issue25252-iface-sources/CMakeLists.txt

## Purpose
This file defines build targets such as fortran_source_iface_sources, lib25252-iface-sources.

## Important APIs/Data Structures
- CMake commands: enable_language, add_library, target_sources, target_link_libraries.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR.
- Source/config inputs mentioned directly: STATIC lib.c.

## Control Flow
- Creates targets in sequence: fortran_source_iface_sources, lib25252-iface-sources.

## Dependencies
- Local file dependencies referenced from this script: STATIC lib.c.

## Integration Points
- Adjacent source files are built into `fortran_source_iface_sources` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: fortran_source_iface_sources, lib25252-iface-sources.
