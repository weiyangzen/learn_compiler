# Research: sources/cmake/Tests/RunCMake/FASTBuild/UnityIsolate-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for FASTBuild generator features including unity builds, compiler properties, and object/shared library handling. Representative cases: Unity1, Unity2, UnityBatchSize, UnityGroup, UnityIsolate, UnityIsolateFileSet.

## Important APIs/Data Structures
- Key CMake commands: `set`, `include`.
- Important state variables: `REGEX_TO_MATCH`.
- Embedded file/fixture references: `main.cpp`, `some_source_file_1.cpp`, `some_source_file_2.cpp`, `some_source_file_3.cpp`, `some_source_file_4.cpp`, `/check.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${RunCMake_SOURCE_DIR}/check.cmake`.
- Touches sibling fixtures or expected-output files: `main.cpp`, `some_source_file_1.cpp`, `some_source_file_2.cpp`, `some_source_file_3.cpp`, `some_source_file_4.cpp`, `/check.cmake`.
- Depends on suite-level command patterns such as `set`, `run_cmake`, `include`, `add_executable`, `file`, `if`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/FASTBuild/UnityIsolate.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/UnityIsolateFileSet-check.cmake`, `sources/cmake/Tests/RunCMake/FASTBuild/UnityIsolateFileSet.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `FASTBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (main.cpp, some_source_file_1.cpp, some_source_file_2.cpp, some_source_file_3.cpp) show which generated or source artifacts the test expects to exist.
