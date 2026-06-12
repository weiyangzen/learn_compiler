# Research: sources/cmake/Tests/Fortran/CMakeLists.txt

## Purpose
This file defines build targets such as hello, world, testf, myfort.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, if, cmake_policy, endif, project, message, set, elseif, execute_process, else.
- Key CMake variables: CMAKE_Fortran_COMPILER_INIT, CMAKE_Fortran_COMPILER_FULLPATH, CMAKE_Fortran_COMPILER, CMAKE_Fortran_FLAGS, output, _LFORTRAN_SC_FLAG, _SHARED, world_def, CMAKE_Fortran_COMPILER_ID, FORTRAN_FUNCTIONS, CMAKE_CURRENT_BINARY_DIR, FortranCInterface_BINARY_DIR.
- Source/config inputs mentioned directly: myc.c, mainc.c, mycxx.cxx, maincxx.c.

## Control Flow
- Starts by declaring the `testf C CXX Fortran` project context.
- Creates targets in sequence: hello, world, testf, myfort, myc, myfort_obj.

## Dependencies
- Local file dependencies referenced from this script: myc.c, mainc.c, mycxx.cxx, maincxx.c.

## Integration Points
- Adjacent source files are built into `hello` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Configured under project declaration `testf C CXX Fortran`.
- Build targets declared: hello, world, testf, myfort, myc, myfort_obj, myc_use_obj, mainc_use_obj.
