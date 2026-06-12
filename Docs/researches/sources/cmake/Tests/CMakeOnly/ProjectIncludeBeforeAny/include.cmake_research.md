# Research: sources/cmake/Tests/CMakeOnly/ProjectIncludeBeforeAny/include.cmake

## Purpose
This CMake script is a focused fixture used by a higher-level test harness. Its purpose is to exercise one command path or validate one narrow behavior with explicit expected results.

## Important APIs/Data Structures
Primary CMake commands exercised: `if`, `message`, `endif`, `set`. Important variables/data holders include `AUTO_INCLUDE`.

## Control Flow
The script is driven by if=2. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `injected include.cmake via CMAKE_PROJECT_*_INCLUDE`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics.
