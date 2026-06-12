# Research: sources/cmake/Tests/RunCMake/set_property/SOURCE_FILE-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Error at SOURCE_FILE\.cmake:1 \(set_property\):` `set_property called with incorrect number of arguments no value provided to` `the DIRECTORY option`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `SOURCE_FILE-result.txt`, `SOURCE_FILE.cmake`. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `SOURCE_FILE-result.txt`, `SOURCE_FILE.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `SOURCE_FILE-result.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
