# Research: sources/cmake/Tests/RunCMake/BuildDepends/CustomCommandDepfile.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `set, cmake_policy, enable_language` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Defined helpers: `check_exists()`, `check_not_exists()` Primary commands: `set()`, `cmake_policy()`, `enable_language()`, `add_custom_command()`, `add_custom_target()`, `add_executable()`, `add_library()`, `add_subdirectory()` Named artifacts: `  OUTPUT topcc.c`, `/topcc.c`, `topccdep.txt`, `/WriteDepfile.cmake`, `topcc ALL DEPENDS topcc.c`, `  OUTPUT topexe.c`

## Control Flow
Execution enters through helper definitions such as `check_exists()`, `check_not_exists()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, `execute_process()`, `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `add_subdirectory(DepfileSubdir)`, `add_subdirectory(DepfileSubdirWithSpace)`, `OUTPUT topcc.c`, `/topcc.c`, `topccdep.txt`, `/WriteDepfile.cmake`, `topcc ALL DEPENDS topcc.c`, `OUTPUT topexe.c`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that timestamp or filesystem-resolution sensitivity can make the test flaky on slow or coarse-grained filesystems; generator-specific branches can diverge as backends evolve; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_custom_command()`, `add_custom_target()`, `add_executable()`, `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
