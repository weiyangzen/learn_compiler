# Research: sources/cmake/Tests/RunCMake/ExternalProject/FetchGitRefs.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Helper entry points: `execGitCommand`, `configureAndBuild`.
- Key CMake commands: `find_package`, `include`, `set`, `file`, `configure_file`, `function`, `execute_process`, `endfunction`, `execGitCommand`, `message`.
- Important state variables: `srcRepo`, `srcDir`, `binDir`.
- Embedded file/fixture references: `/firstFile.txt`, `/FetchGitRefs/CMakeLists.txt`, `/CMakeLists.txt`, `firstFile.txt`, `/secondFile.txt`, `secondFile.txt`, `/thirdFile.txt`, `thirdFile.txt`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions.

## Dependencies
- Includes/modules: `ExternalProject`.
- Touches sibling fixtures or expected-output files: `/firstFile.txt`, `/FetchGitRefs/CMakeLists.txt`, `/CMakeLists.txt`, `firstFile.txt`, `/secondFile.txt`, `secondFile.txt`, `/thirdFile.txt`, `thirdFile.txt`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (/firstFile.txt, /FetchGitRefs/CMakeLists.txt, /CMakeLists.txt, firstFile.txt) show which generated or source artifacts the test expects to exist.
