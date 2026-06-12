# Research: sources/cmake/Tests/RunCMake/Ninja/SubDirSource/CMakeLists.txt

## Purpose
This file is the top-level `SubDirSource` RunCMake driver. It sets generator-specific state, invokes individual test cases, and performs follow-up build or tool checks across the suite. The current file is 6 lines, so it carries orchestration logic rather than a single narrow fixture.

## Important APIs/Data Structures
- Dominant CMake commands: `add_custom_target`, `add_test`, `install`, `message`.
- Declared build objects: targets `SubDirSourceFail`, `SubDirSourceInAll`.

## Control Flow
Top-level execution follows the command sequence `add_custom_target` -> `add_test` -> `install` -> `message`. In practice that means the file establishes suite-wide variables, conditionally chooses cases based on platform/generator state, and then dispatches `run_cmake`, `run_cmake_command`, or helper wrappers to drive configure/build/test phases.

## Dependencies
- Dependencies are intentionally light; this artifact relies mainly on the naming conventions and directory layout of the surrounding RunCMake test suite.

## Integration Points
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes.cmake`, `sources/cmake/Tests/RunCMake/ParseImplicitData/CMakeLists.txt`.

## Risks
- The main risk is semantic drift between this narrow fixture and the broader behavior it is meant to represent.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/SubDirSource/CMakeLists.txt`.
- Configured targets: `SubDirSourceFail`, `SubDirSourceInAll`.
