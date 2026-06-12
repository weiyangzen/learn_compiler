# Research: sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake

## Purpose
This file is the top-level `OBJECT_NAME` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 115 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Defined helpers: function `run_build_test`, function `run_install_test`.
- Dominant CMake commands: `cmake_minimum_required`, `include`, `function`, `set`, `run_cmake`, `run_cmake_command`, `endfunction`, `list`, `run_build_test`, `run_install_test`.
- Included modules/scripts: `RunCMake`, `"${RunCMake_BINARY_DIR}/Inspect-build/info.cmake"`.
- Important state variables: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`, `prefix`, `cmf_subdir`, `config_subdir`, `path`, `RunCMake_TEST_FAILED`, `obj_subdir`, `CMAKE_OSX_ARCHITECTURES`.

## Control Flow
Top-level execution follows the command sequence `cmake_minimum_required` -> `include` -> `function` -> `set` -> `run_cmake` -> `run_cmake_command` -> `endfunction` -> `list`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Included scripts/modules: `RunCMake`, `"${RunCMake_BINARY_DIR}/Inspect-build/info.cmake"`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- Integration is primarily convention-based: the file participates because its name and location are discovered by the surrounding RunCMake case.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.
- Orchestration helpers present: `run_cmake`, `run_cmake_command`, `run_build_test`, `run_install_test`.
