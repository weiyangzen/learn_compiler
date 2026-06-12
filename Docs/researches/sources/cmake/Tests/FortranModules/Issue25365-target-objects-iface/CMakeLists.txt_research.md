# Research: sources/cmake/Tests/FortranModules/Issue25365-target-objects-iface/CMakeLists.txt

## Purpose
This file defines build targets such as fortran_target_objects_sources_iface, fortran_target_objects_sources_iface_bridge, lib25365-target-objects-iface.

## Important APIs/Data Structures
- CMake commands: enable_language, add_library, target_sources, target_link_libraries.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR.

## Control Flow
- Creates targets in sequence: fortran_target_objects_sources_iface, fortran_target_objects_sources_iface_bridge, lib25365-target-objects-iface.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `fortran_target_objects_sources_iface` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: fortran_target_objects_sources_iface, fortran_target_objects_sources_iface_bridge, lib25365-target-objects-iface.
