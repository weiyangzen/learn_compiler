# Research: sources/cmake/Tests/RunCMake/FASTBuild/UnityFileSetProperties-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for FASTBuild generator features including unity builds, compiler properties, and object/shared library handling. Representative cases: Unity1, Unity2, UnityBatchSize, UnityGroup, UnityIsolate, UnityIsolateFileSet.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `return`, `endif`, `file`, `foreach`, `elseif`, `list`, `endforeach`.
- Important state variables: `fbuild_bff`, `RunCMake_TEST_FAILED`, `in_excluded_files`, `excluded_sources`, `expected_source`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `set`, `run_cmake`, `include`, `add_executable`, `file`, `if`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/FASTBuild/UnityFileSetProperties.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `FASTBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
