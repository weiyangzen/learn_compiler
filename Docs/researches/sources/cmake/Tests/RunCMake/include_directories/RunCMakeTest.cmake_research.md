# Research: sources/cmake/Tests/RunCMake/include_directories/RunCMakeTest.cmake

## Purpose
- This is the top-level driver for the `RunCMake/include_directories` suite. It enumerates individual scenarios and feeds them into the shared `RunCMake` harness.
- Its job is orchestration rather than domain logic: it selects cases, sets per-case options, and gates platform-specific coverage.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `include()`, `set()`, `run_cmake()`.
- The central API surface is the shared harness macro family such as `run_cmake()`, `run_cmake_with_options()`, `run_cmake_command()`, and any helper functions defined locally.
- Notable variables or symbolic tokens present in the file: `DCMAKE_INSTALL_PREFIX`, `TID`, `CMP0021`.

## Control Flow
- Control flow is linear orchestration: include the harness, optionally define helper functions, then dispatch named cases in a deterministic order.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/include_directories` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- It depends directly on the `RunCMake` helper module and on every scenario file named in its `run_cmake*` calls.

## Integration Points
- The main integration point is the `RunCMake/include_directories` harness, which executes or references this file as part of an isolated regression scenario.
- This file is the fan-out point that integrates individual case scripts with the shared compare-against-fixtures machinery.

## Risks
- The main risk is semantic drift between the test's narrow expectation and the broader CMake behavior it is intended to pin down.

## Test/Build Signals
- This artifact contributes to `RunCMake/include_directories` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- The driver currently dispatches roughly 8 explicit harness calls, which indicates the breadth of scenario coverage centralized here.
