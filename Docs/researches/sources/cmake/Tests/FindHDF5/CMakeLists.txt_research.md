# Research: sources/cmake/Tests/FindHDF5/CMakeLists.txt

## Purpose
This file registers a CTest-driven build-and-test invocation for the directory-level module check.

## Important APIs/Data Structures
- CMake commands: set, if, list, endif, add_test, foreach, endforeach, continue, else, set_property.
- Key CMake variables: CMAKE_CTEST_COMMAND, CMake_SOURCE_DIR, CMake_BINARY_DIR, build_generator_args, build_options, test_langs, variant, lang, CMake_TEST_FindHDF5_${variant, test_kind, wrapper_langs, wrapper.

## Control Flow
- Registers test entry points: FindHDF5.Default, FindHDF5.${variant}, FindHDF5.${variant}-Wrapper.
- Delegates actual configure/build/test execution to `ctest --build-and-test`, making this file a wrapper rather than the direct build script.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- CTest consumes the registered tests (`FindHDF5.Default` and peers) as the observable pass/fail integration point.

## Risks
- Configuration-specific generator expressions mean multi-config and single-config generators may exercise slightly different paths.

## Test/Build Signals
- Test registrations present: FindHDF5.Default, FindHDF5.${variant}, FindHDF5.${variant}-Wrapper.
- Success is measured via an outer `ctest --build-and-test` invocation, so both configure and test execution must pass.
