# Research: sources/cmake/Tests/RunCMake/file-RPATH/RunCMakeTest.cmake

## Purpose
This harness driver enumerates the `file-RPATH` scenarios and dispatches them through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Primary CMake commands: `include, run_cmake_command, if, endif, block, set, run_cmake_with_options, endblock`. Key variables referenced: `CMAKE_COMMAND, RunCMake_SOURCE_DIR, RunCMake_BINARY_DIR, RunCMake_TEST_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake_command, if, endif, block, set` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `/ELF.cmake, /XCOFF.cmake, /TextCheck.cmake, /TextCheckEmpty.cmake, /TextChange.cmake, /TextChangeEmpty.cmake, /TextSet.cmake, /TextSetEmpty.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
This file is the integration hub for `file-RPATH`. It binds individual scenarios, expected output files, and optional build or configure sub-steps into one harness entry point.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake_command, if, endif, block, set`. This file is itself the directory-level map of which scenarios should configure, fail, or emit golden output. File snapshot: include(RunCMake) run_cmake_command(ELF ${CMAKE_COMMAND} -P ${RunCMake_SOURCE_DIR}/ELF.cmake) if(CMAKE_SYSTEM_NAME STREQUAL "AIX") run_cmake_command(XCOFF ${CMAKE_COMMAND} -P ${RunCMake_SOURCE_DIR}/XCOFF.cmake)
