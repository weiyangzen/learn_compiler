# Research: sources/cmake/Tests/RunCMake/find_library/RunCMakeTest.cmake

## Purpose
This harness driver enumerates the `find_library` scenarios and dispatches them through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Primary CMake commands: `include, run_cmake, run_cmake_with_options, if, endif, run_cmake_script, find_program, cmake_host_system_information, set, else`. Key variables referenced: `RunCMake_BINARY_DIR, RunCMake_SOURCE_DIR, ARCH, REG, registry_data`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake, run_cmake_with_options, if, endif, run_cmake_script` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `reg.exe`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
This file is the integration hub for `find_library`. It binds individual scenarios, expected output files, and optional build or configure sub-steps into one harness entry point.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake, run_cmake_with_options, if, endif, run_cmake_script`. This file is itself the directory-level map of which scenarios should configure, fail, or emit golden output. File snapshot: include(RunCMake) run_cmake(ConfigureLogTransitions) run_cmake(ConfigureLogTransitionsSuppressed) run_cmake(Created)
