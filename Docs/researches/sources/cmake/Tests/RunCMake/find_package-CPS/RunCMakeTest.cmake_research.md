# Research: sources/cmake/Tests/RunCMake/find_package-CPS/RunCMakeTest.cmake

## Purpose
This harness driver enumerates the `find_package-CPS` scenarios and dispatches them through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_cmake_build`. Primary CMake commands: `include, function, set, if, else, endif, list, run_cmake, run_cmake_command, endfunction`. Key variables referenced: `RunCMake_BINARY_DIR, test, ARGC, ARGV1, _build_type, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `function, set, if, else, endif` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
This file is the integration hub for `find_package-CPS`. It binds individual scenarios, expected output files, and optional build or configure sub-steps into one harness entry point.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `include, function, set, if, else, endif`. This file is itself the directory-level map of which scenarios should configure, fail, or emit golden output. File snapshot: include(RunCMake) function(run_cmake_build test) set(RunCMake_TEST_BINARY_DIR ${RunCMake_BINARY_DIR}/${test}-build) if(${ARGC} EQUAL 2)
