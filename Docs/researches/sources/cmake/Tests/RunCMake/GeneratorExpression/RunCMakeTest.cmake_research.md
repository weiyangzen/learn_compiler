# Research: sources/cmake/Tests/RunCMake/GeneratorExpression/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake driver. It defines helper functions, selects generator- or platform-specific branches, and enumerates the individual test cases that the CMake regression harness should execute for this feature area.

## Important APIs/Data Structures
- Key CMake commands used: `include()`, `set()`, `run_cmake()`, `function()`, `if()`, `list()`, `else()`, `endif()`, `block()`, `unset()`, `endblock()`, `run_cmake_command()`, ....
- Local abstractions: `run_cmake_build`, `run_cmake_build_target`, `run_linker_genex`, `exec_linker_genex` package repeated harness behavior.
- Important variables/data carriers: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_VARIANT_DESCRIPTION`, `RunCMake_TEST_EXPECT_stderr`.
- Argument parsing is done with `cmake_parse_arguments`, which turns optional flags into structured control variables for helper functions.

## Control Flow
- The file starts by defining reusable helpers, then configures shared state such as build-tree paths, generator-specific options, or environment normalization.
- It dispatches individual scenarios via `run_cmake`, `run_cmake_with_options`, or `run_cmake_command`, often in conditional branches keyed by generator, platform, or available tools.
- When a scenario needs more than configure-time validation, the harness follows configuration with explicit build, install, or `ctest` steps and then leaves result comparison to the RunCMake framework.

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
- The presence of `run_cmake_command` means the case exercises build, install, or test execution in addition to configure-time behavior.
- The script reuses build trees in some paths, which helps multi-step tests but can hide state-leakage bugs if not reset carefully.
