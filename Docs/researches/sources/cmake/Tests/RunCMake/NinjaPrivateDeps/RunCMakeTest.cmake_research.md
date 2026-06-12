# Research: sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake

## Purpose
This file is the top-level `NinjaPrivateDeps` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 30 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Defined helpers: function `compile_source`, function `compile_target`.
- Dominant CMake commands: `include`, `function`, `set`, `endif`, `run_cmake_command`, `endfunction`, `run_cmake`, `compile_source`, `compile_target`.
- Included modules/scripts: `RunCMake`.
- Important state variables: `config`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`.

## Control Flow
Top-level execution follows the command sequence `include` -> `function` -> `set` -> `endif` -> `run_cmake_command` -> `endfunction` -> `run_cmake` -> `compile_source`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Included scripts/modules: `RunCMake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/hello.cpp`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/hello.cpp`.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`.
- Orchestration helpers present: `run_cmake_command`, `run_cmake`.
