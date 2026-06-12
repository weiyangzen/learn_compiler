# Research: sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake

## Purpose
This file is the top-level `Ninja` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 467 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Defined helpers: function `run_NinjaToolMissing`, function `run_Intl`, function `run_NoWorkToDo`, function `run_WithBuild`, function `run_VerboseBuild`, function `run_VerboseBuildShort`, function `run_CMP0058`, function `run_CommandConcat`.
- Dominant CMake commands: `include`, `set`, `execute_process`, `if`, `message`, `else`, `endif`, `unset`, `run_cmake`, `function`.
- Included modules/scripts: `RunCMake`.
- Important state variables: `RunCMake_GENERATOR`, `RunCMake_GENERATOR_IS_MULTI_CONFIG`, `ninja_version`, `RunCMake_MAKE_PROGRAM`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OUTPUT_MERGE`, `maybe_MAKE_PROGRAM`, `SubDir_all`, `SubDir_test`.

## Control Flow
Top-level execution follows the command sequence `include` -> `set` -> `execute_process` -> `if` -> `message` -> `else` -> `endif` -> `unset`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Included scripts/modules: `RunCMake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/dep.c`, `sources/cmake/Tests/RunCMake/Ninja/top.c`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/dep.c`, `sources/cmake/Tests/RunCMake/Ninja/top.c`.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Orchestration helpers present: `run_cmake`, `run_NinjaToolMissing`, `run_cmake_command`, `run_Intl`, `run_cmake_script`, `run_NoWorkToDo`, `run_WithBuild`, `run_VerboseBuild`, `run_VerboseBuildShort`, `run_CMP0058`.
