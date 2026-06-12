# Research: sources/cmake/Tests/FortranModules/ModulesViaTargetObjectsSource/CMakeLists.txt

## Purpose
This file defines build targets such as mvtos_obj, mvtos_lib, mvtos_use.

## Important APIs/Data Structures
- CMake commands: add_library, target_link_libraries.

## Control Flow
- Creates targets in sequence: mvtos_obj, mvtos_lib, mvtos_use.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `mvtos_obj` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: mvtos_obj, mvtos_lib, mvtos_use.
