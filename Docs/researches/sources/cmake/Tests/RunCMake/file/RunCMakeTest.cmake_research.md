# Research: sources/cmake/Tests/RunCMake/file/RunCMakeTest.cmake

## Purpose
This harness driver enumerates the `file` scenarios and dispatches them through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Primary CMake commands: `include, run_cmake, run_cmake_script, run_cmake_command, if, endif, block, set, file, foreach`. Key variables referenced: `CMAKE_COMMAND, RunCMake_SOURCE_DIR, RunCMake_BINARY_DIR, link, RunCMake_MAKE_PROGRAM, ninja_out, ninja_version, RunCMake_TEST_BINARY_DIR, tf_1, fs_delay`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake, run_cmake_script, run_cmake_command, if, endif` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `/GLOB-error-CONFIGURE_DEPENDS-SCRIPT_MODE.cmake, READ_SYMLINK-target.txt, /test/1.txt, /test/sub/2.txt, /test/3.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
This file is the integration hub for `file`. It binds individual scenarios, expected output files, and optional build or configure sub-steps into one harness entry point.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed. Larger fixtures and logs are harder to audit and may accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake, run_cmake_script, run_cmake_command, if, endif`. This file is itself the directory-level map of which scenarios should configure, fail, or emit golden output. File snapshot: include(RunCMake) run_cmake(TOUCH) run_cmake(TOUCH-error-in-source-directory) run_cmake(TOUCH-error-missing-directory)
