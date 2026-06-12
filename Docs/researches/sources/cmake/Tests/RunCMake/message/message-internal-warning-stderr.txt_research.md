# Research: sources/cmake/Tests/RunCMake/message/message-internal-warning-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Warning \(author\) in message-internal-warning\.cmake:` `A logical block opening on the line` `.*Tests/RunCMake/message/message-internal-warning\.cmake:4 \(macro\)`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `message-internal-warning.cmake`. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `message-internal-warning.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
