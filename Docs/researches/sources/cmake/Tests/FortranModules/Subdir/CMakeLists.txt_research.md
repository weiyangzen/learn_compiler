# Research: sources/cmake/Tests/FortranModules/Subdir/CMakeLists.txt

## Purpose
This file defines build targets such as subdir_mods2.

## Important APIs/Data Structures
- CMake commands: add_library, target_include_directories.
- Key CMake variables: CMAKE_CURRENT_BINARY_DIR.

## Control Flow
- Creates targets in sequence: subdir_mods2.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `subdir_mods2` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: subdir_mods2.
