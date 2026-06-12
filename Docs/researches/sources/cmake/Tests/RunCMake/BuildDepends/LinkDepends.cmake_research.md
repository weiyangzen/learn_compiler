# Research: sources/cmake/Tests/RunCMake/BuildDepends/LinkDepends.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, include, cmake_path` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `include()`, `cmake_path()`, `add_library()`, `target_link_directories()`, `target_link_libraries()`, `add_executable()`, `set()` Named artifacts: `/../LinkDependsExternalLibrary-build/ExternalLibrary-debug.cmake`, `LinkDependsLib SHARED LinkDependsLib.c`, `LinkDependsExe LinkDependsExe.c`, `LinkDependsLib2 SHARED ../LinkDependsLib.c`, `LinkDependsExe2 ../LinkDependsExe.c`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include("${CMAKE_BINARY_DIR}/../LinkDependsExternalLibrary-build/ExternalLibrary-debug.cmake")`, `add_subdirectory("With Space")`, `/../LinkDependsExternalLibrary-build/ExternalLibrary-debug.cmake`, `LinkDependsLib SHARED LinkDependsLib.c`, `LinkDependsExe LinkDependsExe.c`, `LinkDependsLib2 SHARED ../LinkDependsLib.c`, `LinkDependsExe2 ../LinkDependsExe.c`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, `add_executable()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
