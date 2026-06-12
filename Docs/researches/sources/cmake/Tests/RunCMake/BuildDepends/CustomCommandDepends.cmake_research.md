# Research: sources/cmake/Tests/RunCMake/BuildDepends/CustomCommandDepends.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `cmake_policy, enable_language, add_custom_command` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `enable_language()`, `add_custom_command()`, `add_custom_target()`, `add_executable()`, `set()`, `if()`, `add_subdirectory()` Named artifacts: `OUTPUT main.c`, `  DEPFILE main.c`, `main.c.in`, `main.c`, `/GenerateDepFile.cmake`, `mainc ALL DEPENDS main.c`

## Control Flow
Branching is driven by CMake conditionals like `if`, `else`, `foreach`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, `file()`, `execute_process()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(\"${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/Makefile.cmake\")`, `include(\"${CMAKE_CURRENT_BINARY_DIR}/\${DEPEND_INFO_FILE}\")`, `add_subdirectory("With Space")`, `OUTPUT main.c`, `DEPFILE main.c`, `main.c.in`, `main.c`, `/GenerateDepFile.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that generator-specific branches can diverge as backends evolve; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_custom_command()`, `add_custom_target()`, `add_executable()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
