# Research: sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckTypeSize`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: check_type_size, set, configure_file, add_executable, add_test, project, include, include_directories. Key variables: CMAKE_CURRENT_SOURCE_DIR, CMAKE_EXTRA_INCLUDE_FILES, CMAKE_REQUIRED_INCLUDES, SIZEOF_BOOL, SIZEOF_CHAR, SIZEOF_DATA_PTR, SIZEOF_INT, SIZEOF_LONG, SIZEOF_LONG_LONG, SIZEOF_NS_CLASSMEMBER_BOOL, SIZEOF_NS_CLASSMEMBER_CHAR, SIZEOF_NS_CLASSMEMBER_INT.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CMAKE_EXTRA_INCLUDE_FILES somestruct.h, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CMAKE_EXTRA_INCLUDE_FILES someclass.hxx, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/config.h.in config.h, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/config.hxx.in config.hxx, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CheckTypeSize CheckTypeSize.c, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CheckTypeSizeCXX CheckTypeSize.cxx. It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as check_type_size, set, configure_file, add_executable, add_test, project, include, include_directories. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CMAKE_EXTRA_INCLUDE_FILES somestruct.h, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CMAKE_EXTRA_INCLUDE_FILES someclass.hxx, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/config.h.in config.h, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/config.hxx.in config.hxx, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CheckTypeSize CheckTypeSize.c, sources/cmake/Tests/RunCMake/CheckModules/CheckTypeSize/CheckTypeSizeCXX CheckTypeSize.cxx. File snapshot: project(CheckTypeSize) # Check C types include(CheckTypeSize) check_type_size("void*"     SIZEOF_DATA_PTR) check_type_size(char        SIZEOF_CHAR)
