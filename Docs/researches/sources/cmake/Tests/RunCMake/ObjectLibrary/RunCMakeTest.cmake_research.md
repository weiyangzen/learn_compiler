# Research: sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake

## Purpose
This file is the top-level `ObjectLibrary` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 96 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Defined helpers: function `run_Dependencies`.
- Dominant CMake commands: `include`, `run_cmake`, `if`, `set`, `list`, `run_cmake_with_options`, `else`, `endif`, `file`, `run_cmake_command`.
- Included modules/scripts: `RunCMake`.
- Important state variables: `osx_archs`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, `fs_delay`, `CMAKE_OSX_ARCHITECTURES`.

## Control Flow
Top-level execution follows the command sequence `include` -> `run_cmake` -> `if` -> `set` -> `list` -> `run_cmake_with_options` -> `else` -> `endif`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Included scripts/modules: `RunCMake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/ObjectLibrary/depends_obj0.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/depends_obj1.c`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/ObjectLibrary/depends_obj0.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/depends_obj1.c`.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.
- Orchestration helpers present: `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, `run_object_lib_build`, `run_object_lib_build2`, `run_Dependencies`.
