# Research: sources/cmake/Tests/RunCMake/GeneratorPlatform/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake driver. It defines helper functions, selects generator- or platform-specific branches, and enumerates the individual test cases that the CMake regression harness should execute for this feature area.

## Important APIs/Data Structures
- Key CMake commands used: `include()`, `set()`, `run_cmake()`, `if()`, `else()`, `endif()`, `unset()`, `run_cmake_with_options()`, `cmake_host_system_information()`, `cmake_path()`, `file()`, `list()`, ....
- Important variables/data carriers: `RunCMake_TEST_OPTIONS`, `RunCMake_GENERATOR_PLATFORM`, `RunCMake_TEST_VARIANT_DESCRIPTION`, `RunCMake_TEST_EXPECT_stderr`, `CMAKE_POLICY_DEFAULT_CMP0149`.

## Control Flow
- It dispatches individual scenarios via `run_cmake`, `run_cmake_with_options`, or `run_cmake_command`, often in conditional branches keyed by generator, platform, or available tools.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.

## Integration Points
- This file is the integration hub for its directory: every companion source, fixture, and checker is reachable through the cases it dispatches.
- Its variable conventions determine where build trees live and which reference files are matched during result validation.

## Risks
- Because the harness centralizes many branches, small changes in variable setup can invalidate large groups of tests at once or silently skip intended coverage.
- Generator- or platform-conditioned logic can leave gaps when CI lacks the required host tools, SDKs, or generators.

## Test/Build Signals
- Primary build/test signal: the file itself enumerates which named scenarios run in this suite and whether they stop at configure or continue into build/install/ctest steps.
