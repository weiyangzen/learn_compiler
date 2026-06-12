# Research: sources/cmake/Tests/FortranModules/Issue25365-target-objects/CMakeLists.txt

## Purpose
This file defines build targets such as fortran_target_objects_sources, lib25365-target-objects.

## Important APIs/Data Structures
- CMake commands: enable_language, add_library.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR.

## Control Flow
- Creates targets in sequence: fortran_target_objects_sources, lib25365-target-objects.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `fortran_target_objects_sources` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: fortran_target_objects_sources, lib25365-target-objects.
