# Research: sources/cmake/Tests/RunCMake/Byproducts/CleanByproducts.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, enable_language, set` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Defined helpers: `add_build_event()` Primary commands: `enable_language()`, `set()`, `set_property()`, `macro()`, `cmake_parse_Arguments()`, `add_custom_command()`, `list()`, `if()` Named artifacts: `foo foo.c`, `/bar.cpp.in`, `/bar.c`, ` -E touch foo.c`, `    BYPRODUCTS foo.c`, `foo.c`

## Control Flow
Execution enters through helper definitions such as `add_build_event()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, `else`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `add_custom_command()`, `file()`, `add_custom_target()`, `configure_file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `foo foo.c`, `/bar.cpp.in`, `/bar.c`, `-E touch foo.c`, `BYPRODUCTS foo.c`, `foo.c`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_custom_command()`, `add_executable()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
