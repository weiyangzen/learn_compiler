# Research: sources/cmake/Tests/FortranModules/CMakeLists.txt

## Purpose
This file registers a CTest-driven build-and-test invocation for the directory-level module check; defines build targets such as test_module, test_multi_module, test_use_in_comment_fixedform, test_use_in_comment_freeform.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, if, return, endif, string, set, include, check_fortran_source_compiles, submodule.
- Key CMake variables: CMAKE_Fortran_COMPILER_ID, CMAKE_Fortran_SIMULATE_ID, CMAKE_MAKE_PROGRAM, HAVE_SUBMODULES, CMAKE_CURRENT_SOURCE_DIR, CMAKE_CFG_INTDIR, CMAKE_BUILD_TYPE, CMAKE_CURRENT_BINARY_DIR, CMAKE_CTEST_COMMAND, External_CONFIG_TYPE, External_SOURCE_DIR, External_BINARY_DIR.

## Control Flow
- Starts by declaring the `FortranModules Fortran` project context.
- Creates targets in sequence: test_module, test_multi_module, test_use_in_comment_fixedform, test_use_in_comment_freeform, test_in_interface, test_preprocess.
- Delegates actual configure/build/test execution to `ctest --build-and-test`, making this file a wrapper rather than the direct build script.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `test_module` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Configured under project declaration `FortranModules Fortran`.
- Build targets declared: test_module, test_multi_module, test_use_in_comment_fixedform, test_use_in_comment_freeform, test_in_interface, test_preprocess, test_non_pp_include.
- Success is measured via an outer `ctest --build-and-test` invocation, so both configure and test execution must pass.
