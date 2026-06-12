# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/export-build-database-setup.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CXXModulesCompile`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: set, if, endif, cmake_policy, add_compile_definitions, get_property, unset, else. Key variables: CMAKE_CONFIGURATION_TYPES, CMAKE_CXX_COMPILER, CMAKE_CXX_COMPILER_FRONTEND_VARIANT, CMAKE_CXX_COMPILE_BMI, CMAKE_CXX_COMPILE_OBJECT, CMAKE_CXX_DEPFILE_EXTENSION_REPLACE, CMAKE_CXX_DEPFILE_FORMAT, CMAKE_CXX_EXTENSIONS, CMAKE_CXX_FLAGS, CMAKE_CXX_FLAGS_DEBUG, CMAKE_CXX_FLAGS_RELEASE, CMAKE_CXX_MODULE_BMI_ONLY_FLAG.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on the surrounding RunCMake directory structure, the selected generator, and any compilers or tools enabled by the scenario.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
Multi-config versus single-config path handling is a likely regression surface. experimental C++ modules plumbing and compiler-specific flags can drift quickly.

## Test/Build Signals
Build/test signals come from commands such as set, if, endif, cmake_policy, add_compile_definitions, get_property, unset, else. File snapshot: set(CMAKE_EXPERIMENTAL_EXPORT_BUILD_DATABASE "73194a1d-c0b5-41b9-9190-a4512925e192") # _MBCS default append for MSVC ABI workaround: see CMP0204 # So, force add the default value for all platforms to be consistent. cmake_policy(SET CMP0204 NEW) add_compile_...
