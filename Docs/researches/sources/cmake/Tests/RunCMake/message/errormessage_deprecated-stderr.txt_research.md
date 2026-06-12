# Research: sources/cmake/Tests/RunCMake/message/errormessage_deprecated-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Error \(deprecated\) at errormessage_deprecated\.cmake:3 \(message\):` `This is a deprecation error` `Call Stack \(most recent call first\):`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `errormessage_deprecated-result.txt`, `errormessage_deprecated.cmake`. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `errormessage_deprecated-result.txt`, `errormessage_deprecated.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `errormessage_deprecated-result.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
