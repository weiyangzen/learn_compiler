# Research: sources/cmake/Tests/RunCMake/CheckModules/CheckLinkDirectories.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckModules`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Defined helpers: test_check_result. Primary commands: include, test_check_result, unset, if, endif, enable_language, message, block, check_library_exists, endblock. Key variables: CMAKE_CHECK_SOURCE_COMPILES, CMAKE_CHECK_SOURCE_RUNS, CMAKE_REQUIRED_LIBRARIES, CMAKE_REQUIRED_LINK_DIRECTORIES, HAVE_LIBM, HAVE_SIZEOF_INT, SIZEOF_INT.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckModules/stddef.h, sources/cmake/Tests/RunCMake/CheckModules/stddef.h;stdlib.h, sources/cmake/Tests/RunCMake/CheckModules/string.h, sources/cmake/Tests/RunCMake/CheckModules/errno.h, sources/cmake/Tests/RunCMake/CheckModules/stdlib.h. It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckModules` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as include, test_check_result, unset, if, endif, enable_language, message, block. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckModules/stddef.h, sources/cmake/Tests/RunCMake/CheckModules/stddef.h;stdlib.h, sources/cmake/Tests/RunCMake/CheckModules/string.h, sources/cmake/Tests/RunCMake/CheckModules/errno.h, sources/cmake/Tests/RunCMake/CheckModules/stdlib.h. File snapshot: cmake_policy(SET CMP0075 NEW) enable_language(C) enable_language(CXX) function(test_check_result isSucceed functionName)   if(isSucceed AND NOT IS_NEED_SUCCESS)
