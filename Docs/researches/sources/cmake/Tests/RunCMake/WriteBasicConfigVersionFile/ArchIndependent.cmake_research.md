# Research: sources/cmake/Tests/RunCMake/WriteBasicConfigVersionFile/ArchIndependent.cmake

## Purpose
Exercises the `ARCH_INDEPENDENT` option of `write_basic_config_version_file()` across several compatibility modes and synthetic pointer-size combinations.

## Important APIs/Data Structures
Defines helper functions `test_write_basic_config_version_file_arch_prepare`, `test_write_basic_config_version_file_arch_check`, and `test_write_basic_config_version_file_arch_test`; uses `write_basic_config_version_file`, `include`, `foreach`, and `message(SEND_ERROR)`. Key data includes `_compatibilities`, `CMAKE_SIZEOF_VOID_P`, and the expected suitability booleans.

## Control Flow
The file hard-codes a pointer size, generates config-version files with and without `ARCH_INDEPENDENT`, re-includes those files under simulated consumer architectures, and checks whether `PACKAGE_VERSION_UNSUITABLE` matches expectation for every compatibility mode.

## Dependencies
Depends on the `WriteBasicConfigVersionFile` module and on CMake variables such as `PACKAGE_FIND_VERSION` that the generated config snippets consume.

## Integration Points
Run through the family driver; the generated temporary config-version files live in the binary tree and are immediately consumed within the same script.

## Risks
The test deliberately manipulates `CMAKE_SIZEOF_VOID_P` without a real compiler, so it is tightly bound to module internals rather than end-to-end compiler detection.

## Test/Build Signals
Any mismatch between expected and observed `PACKAGE_VERSION_UNSUITABLE` becomes `message(SEND_ERROR)`, making this a self-validating configure-time regression test.
