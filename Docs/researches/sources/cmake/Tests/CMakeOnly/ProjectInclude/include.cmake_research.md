# Research: sources/cmake/Tests/CMakeOnly/ProjectInclude/include.cmake

## Purpose
This CMake script is a focused fixture used by a higher-level test harness. Its purpose is to exercise one command path or validate one narrow behavior with explicit expected results.

## Important APIs/Data Structures
Primary CMake commands exercised: `set`. Important variables/data holders include `AUTO_INCLUDE`.

## Control Flow
The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `injected include.cmake via CMAKE_PROJECT_*_INCLUDE`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file is part of a regression-oriented test area, so its main risk is unintended semantic drift relative to the harness that consumes it.

## Test/Build Signals
The surrounding harness supplies the final pass/fail signal for this fixture.
