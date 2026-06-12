# Research: sources/cmake/Tests/RunCMake/ExternalProject/BUILD_ALWAYS.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Key CMake commands: `include`, `ExternalProject_Add`.
- Embedded file/fixture references: `/once-configure.cmake`, `/once-build.cmake`, `/once-install.cmake`, `/always-configure.cmake`, `/always-build.cmake`, `/byproduct.txt`, `/always-install.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `ExternalProject`.
- Touches sibling fixtures or expected-output files: `/once-configure.cmake`, `/once-build.cmake`, `/once-install.cmake`, `/always-configure.cmake`, `/always-build.cmake`, `/byproduct.txt`, `/always-install.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (/once-configure.cmake, /once-build.cmake, /once-install.cmake, /always-configure.cmake) show which generated or source artifacts the test expects to exist.
