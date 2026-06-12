# Research: sources/cmake/Tests/FortranOnly/CMakeLists.txt

## Purpose
This file defines build targets such as FortranOnlylib, FortranOnly1, FortranOnly2, preprocess.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, cmake_policy, project, message, set, if, string, endif, else, add_compile_options.
- Key CMake variables: CMAKE_Fortran_COMPILER_ID, CMAKE_Fortran_SIMULATE_ID, _LFORTRAN_SC_FLAG, FortranOnly_BINARY_DIR, test_rc, CMAKE_COMMAND, FortranOnly_SOURCE_DIR, CMAKE_BINARY_DIR, configure_log, CMAKE_MATCH_1, err, CMAKE_GENERATOR.
- Source/config inputs mentioned directly: testfhello.txt.

## Control Flow
- Starts by declaring the `FortranOnly Fortran` project context.
- Creates targets in sequence: FortranOnlylib, FortranOnly1, FortranOnly2, preprocess, IntelIfDef, preprocess_target.

## Dependencies
- Local file dependencies referenced from this script: testfhello.txt.

## Integration Points
- Adjacent source files are built into `FortranOnlylib` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Configured under project declaration `FortranOnly Fortran`.
- Build targets declared: FortranOnlylib, FortranOnly1, FortranOnly2, preprocess, IntelIfDef, preprocess_target, preprocess_source, no_preprocess_target_lower.
