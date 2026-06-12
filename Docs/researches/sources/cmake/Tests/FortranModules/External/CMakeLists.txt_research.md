# Research: sources/cmake/Tests/FortranModules/External/CMakeLists.txt

## Purpose
This file defines build targets such as myext.

## Important APIs/Data Structures
- CMake commands: project, add_library.

## Control Flow
- Starts by declaring the `ExtFort Fortran` project context.
- Creates targets in sequence: myext.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `myext` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Configured under project declaration `ExtFort Fortran`.
- Build targets declared: myext.
