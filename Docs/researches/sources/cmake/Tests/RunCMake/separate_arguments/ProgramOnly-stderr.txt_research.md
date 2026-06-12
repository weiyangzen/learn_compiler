# Research: sources/cmake/Tests/RunCMake/separate_arguments/ProgramOnly-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `CMake Error at ProgramOnly\.cmake:[0-9]+ \(separate_arguments\):` `separate_arguments missing required option: 'UNIX_COMMAND' or` `'WINDOWS_COMMAND' or 'NATIVE_COMMAND'`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `ProgramOnly-result.txt`, `ProgramOnly.cmake`. At the suite level it depends on the `separate_arguments` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `ProgramOnly-result.txt`, `ProgramOnly.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `ProgramOnly-result.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
