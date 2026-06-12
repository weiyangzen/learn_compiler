# Research: sources/cmake/Tests/RunCMake/find_dependency/RunCMakeTest.cmake

## Purpose
This harness driver enumerates the `find_dependency` scenarios and dispatches them through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Primary CMake commands: `include, run_cmake`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
This file is the integration hub for `find_dependency`. It binds individual scenarios, expected output files, and optional build or configure sub-steps into one harness entry point.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake`. This file is itself the directory-level map of which scenarios should configure, fail, or emit golden output. File snapshot: include(RunCMake) # Success tests run_cmake(realistic) run_cmake(basic)
