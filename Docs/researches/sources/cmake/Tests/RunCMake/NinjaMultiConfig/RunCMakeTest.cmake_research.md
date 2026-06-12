# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake

## Purpose
This file is the top-level `NinjaMultiConfig` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 565 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Defined helpers: function `check_files`, function `check_file_contents`, function `run_cmake_configure`, function `run_cmake_build`, function `run_ninja`.
- Dominant CMake commands: `cmake_minimum_required`, `include`, `set`, `unset`, `function`, `cmake_parse_arguments`, `list`, `file`, `foreach`, `if`.
- Included modules/scripts: `RunCMake`, `${RunCMake_TEST_BINARY_DIR}/target_files.cmake`.
- Important state variables: `RunCMake_GENERATOR`, `RunCMake_GENERATOR_IS_MULTI_CONFIG`, `expected`, `RunCMake_TEST_FAILED`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `tgts`, `config_arg`, `RunCMake_TEST_OPTIONS`, `QtX`.

## Control Flow
Top-level execution follows the command sequence `cmake_minimum_required` -> `include` -> `set` -> `unset` -> `function` -> `cmake_parse_arguments` -> `list` -> `file`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Included scripts/modules: `RunCMake`, `${RunCMake_TEST_BINARY_DIR}/target_files.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Orchestration helpers present: `run_cmake`, `run_cmake_command`, `run_cmake_configure`, `run_ninja`, `run_cmake_build`, `run_cmake_with_options`.
