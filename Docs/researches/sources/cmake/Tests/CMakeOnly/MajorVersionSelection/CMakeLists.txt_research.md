# Research: sources/cmake/Tests/CMakeOnly/MajorVersionSelection/CMakeLists.txt

## Purpose
This `CMakeLists.txt` acts as the control file for a focused regression scenario. It sets up variables, commands, and assertions needed for that one test surface.

## Important APIs/Data Structures
Primary CMake commands exercised: `cmake_minimum_required`, `if`, `message`, `endif`, `project`, `else`, `find_package`, `set`, `string`, `math`. Important variables/data holders include `VERSION_VAR`.

## Control Flow
The script is driven by if=10. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
This file has no deep local dependency graph; it relies primarily on the surrounding CMake test harness and standard toolchain behavior.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. The behavior is environment-sensitive because discovery results vary with installed SDKs, compilers, and packaging tools.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics.
