# Research: sources/cmake/Tests/RunCMake/ExternalProject/CMakeLists.txt

## Purpose
Provides the minimal project entry point or fixture target graph consumed by the suite. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `project`, `if`, `cmake_policy`, `endif`, `include`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Includes/modules: `${RunCMake_TEST}.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExternalProject/FetchGitRefs.cmake`.
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExternalProject/EnvVars/CMakeLists.txt`, `sources/cmake/Tests/RunCMake/ExternalProject/FetchGitRefs/CMakeLists.txt`, `sources/cmake/Tests/RunCMake/ExternalProject/Foo/CMakeLists.txt`, `sources/cmake/Tests/RunCMake/ExternalProject/InstallBuilds/CMakeLists.txt`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- As a fixture `CMakeLists.txt`, it is the project that the suite configures or builds to surface the targeted behavior.
