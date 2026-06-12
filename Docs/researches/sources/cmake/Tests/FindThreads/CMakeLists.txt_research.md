# Research: sources/cmake/Tests/FindThreads/CMakeLists.txt

## Purpose
This file registers a CTest-driven build-and-test invocation for the directory-level module check.

## Important APIs/Data Structures
- CMake commands: foreach, add_test, endforeach.
- Key CMake variables: _lang, CMAKE_CTEST_COMMAND, CMake_SOURCE_DIR, CMake_BINARY_DIR, build_generator_args, build_options.

## Control Flow
- Registers test entry points: FindThreads.${_lang}-only.
- Delegates actual configure/build/test execution to `ctest --build-and-test`, making this file a wrapper rather than the direct build script.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- CTest consumes the registered tests (`FindThreads.${_lang}-only` and peers) as the observable pass/fail integration point.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Test registrations present: FindThreads.${_lang}-only.
- Success is measured via an outer `ctest --build-and-test` invocation, so both configure and test execution must pass.
