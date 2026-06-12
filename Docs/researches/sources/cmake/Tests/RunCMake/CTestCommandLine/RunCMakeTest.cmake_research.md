# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/RunCMakeTest.cmake

File profile: CMake script; 787 lines / 32330 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This script is the suite driver for `CTestCommandLine`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `add_test()`, `cmake_policy()`, `configure_file()`, `ctest_test()`, `execute_process()`, `file()`, `function()`, `include()`, `run_cmake()`, `run_cmake_command()`. Included modules: `RunCMake`, `RunCTest`. Local functions/macros: `run_repeat_until_pass_tests()`, `run_repeat_after_timeout_tests()`, `run_repeat_until_fail_tests()`, `run_BadCTestTestfile()`, `run_Subdirectories()`, `run_MergeOutput()`, `run_LabelCount()`, `run_RequiredRegexFoundTest()`. Representative data values: `$ENV{no_proxy},badhostname.invalid`, `${RunCMake_TEST_BINARY_DIR}`, `${RunCMake_TEST_BINARY_DIR}/CTestTestfile.cmake`, `${CMAKE_COMMAND}\`, `Label1;Label2\`, `Label3\`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops. Early returns are used to short-circuit unsupported generators or irrelevant packaging modes. The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`, `RunCTest`. It depends on an available `ctest` executable and the RunCMake helper modules.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `add_test()`, `cmake_policy()`, `configure_file()`, `ctest_test()`, `execute_process()`, `file()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
