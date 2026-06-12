# Research: sources/cmake/Tests/FindJNI/CMakeLists.txt

## Purpose
This file registers a CTest-driven build-and-test invocation for the directory-level module check.

## Important APIs/Data Structures
- CMake commands: foreach, add_test, endforeach.
- Key CMake variables: test, CMAKE_CTEST_COMMAND, CMake_SOURCE_DIR, CMake_BINARY_DIR, build_generator_args, build_options.

## Control Flow
- Registers test entry points: FindJNI.${test}.
- Delegates actual configure/build/test execution to `ctest --build-and-test`, making this file a wrapper rather than the direct build script.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- CTest consumes the registered tests (`FindJNI.${test}` and peers) as the observable pass/fail integration point.

## Risks
- Configuration-specific generator expressions mean multi-config and single-config generators may exercise slightly different paths.

## Test/Build Signals
- Test registrations present: FindJNI.${test}.
- Success is measured via an outer `ctest --build-and-test` invocation, so both configure and test execution must pass.
