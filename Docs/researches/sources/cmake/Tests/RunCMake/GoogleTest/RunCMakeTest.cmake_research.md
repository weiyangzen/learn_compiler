# Research: sources/cmake/Tests/RunCMake/GoogleTest/RunCMakeTest.cmake

## Purpose
This file is the GoogleTest-specific RunCMake driver. It reuses build trees, configures discovery-mode variants, builds helper targets, and runs `ctest` commands that verify registration, timeout handling, launcher behavior, and output parsing.

## Important APIs/Data Structures
- Key CMake commands used: `include()`, `unset()`, `if()`, `set()`, `else()`, `endif()`, `function()`, `file()`, `run_cmake_with_options()`, `run_cmake_command()`, `endfunction()`, `return()`, ....
- Local abstractions: `run_GoogleTest`, `run_Launcher_CMP0178`, `run_GoogleTestXML`, `run_GoogleTest_discovery_timeout`, `run_GoogleTest_discovery_arg_change`, `run_GoogleTest_discovery_multi_config`, `run_GoogleTest_discovery_test_list`, `run_GoogleTest_discovery_flush_script`, `run_GoogleTest_discovery_test_list_scoped`, `run_GoogleTest_discovery_test_list_extra_args`, `run_GoogleTest_LegacyParser`, `run_GoogleTest_DEF_SOURCE_LINE` package repeated harness behavior.
- Important variables/data carriers: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`.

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
