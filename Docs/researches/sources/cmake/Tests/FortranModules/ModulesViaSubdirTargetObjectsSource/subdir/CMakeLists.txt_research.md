# Research: sources/cmake/Tests/FortranModules/ModulesViaSubdirTargetObjectsSource/subdir/CMakeLists.txt

## Purpose
This file defines build targets such as mvstos_obj.

## Important APIs/Data Structures
- CMake commands: add_library.

## Control Flow
- Creates targets in sequence: mvstos_obj.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `mvstos_obj` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: mvstos_obj.
