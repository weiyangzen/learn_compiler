# Research: sources/cmake/Tests/RunCMake/PVSStudio/RunCMakeTest.cmake

## Purpose
This file is the top-level `PVSStudio` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 17 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Defined helpers: function `run_pvs`.
- Dominant CMake commands: `include`, `set`, `function`, `file`, `run_cmake`, `run_cmake_command`, `endfunction`, `run_pvs`.
- Included modules/scripts: `RunCMake`.
- Important state variables: `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`.

## Control Flow
Top-level execution follows the command sequence `include` -> `set` -> `function` -> `file` -> `run_cmake` -> `run_cmake_command` -> `endfunction` -> `run_pvs`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Included scripts/modules: `RunCMake`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- Integration is primarily convention-based: the file participates because its name and location are discovered by the surrounding RunCMake case.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/PVSStudio/RunCMakeTest.cmake`.
- Orchestration helpers present: `run_cmake`, `run_cmake_command`, `run_pvs`.
