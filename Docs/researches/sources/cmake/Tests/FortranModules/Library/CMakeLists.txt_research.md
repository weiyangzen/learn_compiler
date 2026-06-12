# Research: sources/cmake/Tests/FortranModules/Library/CMakeLists.txt

## Purpose
This file defines build targets such as subdir_mods, subdir_exe, cycleA, cycleB.

## Important APIs/Data Structures
- CMake commands: include_directories, add_library, add_executable, target_link_libraries, if, set_target_properties, endif.
- Key CMake variables: Library_MODDIR.

## Control Flow
- Creates targets in sequence: subdir_mods, subdir_exe, cycleA, cycleB.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `subdir_mods` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: subdir_mods, subdir_exe, cycleA, cycleB.
