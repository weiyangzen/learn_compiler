# Research: sources/cmake/Tests/CMakeOnly/ProjectIncludeBeforeAny/CMakeLists.txt

## Purpose
This `CMakeLists.txt` acts as the control file for a focused regression scenario. It sets up variables, commands, and assertions needed for that one test surface.

## Important APIs/Data Structures
Primary CMake commands exercised: `set`, `project`, `if`, `message`, `endif`. Important variables/data holders include `FOO`.

## Control Flow
The script is driven by if=1. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `injected include.cmake via CMAKE_PROJECT_*_INCLUDE`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics.
