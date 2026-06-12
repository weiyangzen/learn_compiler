# Research: sources/cmake/Tests/RunCMake/FASTBuild/check.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for FASTBuild generator features including unity builds, compiler properties, and object/shared library handling. Representative cases: Unity1, Unity2, UnityBatchSize, UnityGroup, UnityIsolate, UnityIsolateFileSet.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `return`, `endif`, `file`.
- Important state variables: `fbuild_bff`, `RunCMake_TEST_FAILED`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `set`, `run_cmake`, `include`, `add_executable`, `file`, `if`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/FASTBuild/DisableCaching-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/DisableDistribution-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/ImportedObjectLib-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/InterfaceWithPrivateSource-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/SetCompilerProps-check.cmake`.
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/FASTBuild/DisableCaching-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/DisableDistribution-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/ImportedObjectLib-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/InterfaceWithPrivateSource-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/SetCompilerProps-check.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `FASTBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
