# Research: sources/cmake/Tests/RunCMake/BuildDepends/Custom-Symbolic-and-Byproduct.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `add_custom_command, set_property, add_custom_target` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `add_custom_command()`, `set_property()`, `add_custom_target()`, `add_dependencies()`, `file()`, `if()`, `set()`, `else()`

## Control Flow
Branching is driven by CMake conditionals like `if`, `else`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that timestamp or filesystem-resolution sensitivity can make the test flaky on slow or coarse-grained filesystems; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
