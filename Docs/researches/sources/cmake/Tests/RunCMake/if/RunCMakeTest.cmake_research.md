# Research: sources/cmake/Tests/RunCMake/if/RunCMakeTest.cmake

## Purpose
- This is the top-level driver for the `RunCMake/if` suite. It enumerates individual scenarios and feeds them into the shared `RunCMake` harness.
- Its job is orchestration rather than domain logic: it selects cases, sets per-case options, and gates platform-specific coverage.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `include()`, `run_cmake()`, `if()`, `get_unix_uid()`, `run_cmake_with_options()`, `endif()`.
- The central API surface is the shared harness macro family such as `run_cmake()`, `run_cmake_with_options()`, `run_cmake_command()`, and any helper functions defined locally.
- Notable variables or symbolic tokens present in the file: `NOT`, `MSYS`, `STREQUAL`, `DNO_WRITABLE_DIR`.

## Control Flow
- Control flow is linear orchestration: include the harness, optionally define helper functions, then dispatch named cases in a deterministic order.
- Conditional branches guard platform-specific cases, so coverage changes with host OS, generator family, architecture, or policy defaults.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/if` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- It depends directly on the `RunCMake` helper module and on every scenario file named in its `run_cmake*` calls.

## Integration Points
- The main integration point is the `RunCMake/if` harness, which executes or references this file as part of an isolated regression scenario.
- This file is the fan-out point that integrates individual case scripts with the shared compare-against-fixtures machinery.

## Risks
- Parser and control-structure tests can break when grammar diagnostics, policy defaults, or variable scope rules evolve.

## Test/Build Signals
- This artifact contributes to `RunCMake/if` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- The driver currently dispatches roughly 17 explicit harness calls, which indicates the breadth of scenario coverage centralized here.
