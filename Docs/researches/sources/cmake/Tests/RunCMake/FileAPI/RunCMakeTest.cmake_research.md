# Research: sources/cmake/Tests/RunCMake/FileAPI/RunCMakeTest.cmake

## Purpose
This CMake script is a `FileAPI` test input or helper. It drives one focused behavior in the RunCMake suite, with the filename `RunCMakeTest.cmake` identifying the scenario under test and the file content providing the concrete commands or policy settings that trigger the expected output.

## Important APIs/Data Structures
Important interfaces come from the commands present in the file: `include`, `cmake_policy`, `function`, `if`, `return`, `endif`, `list`, `set`, `file`, `execute_process`. Data is mainly carried through normal CMake variables, cache definitions, directory properties, package properties, or FetchContent metadata depending on the scenario.

## Control Flow
Control flow is linear and declarative: CMake reads the script top to bottom, applies variable setup, then executes the key commands that either succeed, emit diagnostics, or populate state for later verification. In this file, the operative content is: include(RunCMake) cmake_policy(SET CMP0140 NEW) function(validate_fileapi_schema schema) if(NOT ARGN) return() endif() list(JOIN ARGN "\n" file_list) set(file_list_file ${RunCMake_TEST_BINARY_DIR}/check_file_list.txt) file(WRITE "${file_...

## Dependencies
Dependencies visible in the listed subset are `RunCMake`. The script also depends on the surrounding RunCMake harness to execute it, compare outputs, and select any `-stdout`, `-stderr`, or `-result` companions.

## Integration Points
Integration points within the allowed subset are `sources/cmake/Tests/RunCMake/FileAPI/CMakeLists.txt`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateful-check.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateful-check.py`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateful-prep.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateful.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateless-check.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateless-check.py`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateless-prep.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/ClientStateless.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/DuplicateStateless-check.cmake`, `sources/cmake/Tests/RunCMake/FileAPI/DuplicateStateless-check.py`, `sources/cmake/Tests/RunCMake/FileAPI/DuplicateStateless-prep.cmake`. When this file is a helper rather than the primary test case, the neighboring driver scripts in `sources/cmake/Tests/RunCMake/FileAPI` import or execute it to shape a larger scenario.

## Risks
Risk centers on brittle expectation coupling: even small wording changes in CMake diagnostics, package resolution order, policy defaults, or generated paths can invalidate the scenario. Relative paths and variable inheritance are also easy sources of false failures in RunCMake tests.

## Test/Build Signals
Test/build signals come from whether the RunCMake harness expects success, failure, stdout text, stderr text, or a result code for `RunCMakeTest`. If the file configures a nested project, the build signal is the successful configure or build of that nested fixture rather than standalone execution.
