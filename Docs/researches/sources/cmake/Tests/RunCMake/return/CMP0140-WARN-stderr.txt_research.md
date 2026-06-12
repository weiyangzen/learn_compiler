# Research: sources/cmake/Tests/RunCMake/return/CMP0140-WARN-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `CMake Warning \(policy\) at CMP0140-WARN\.cmake:[0-9]+ \(return\):` `Policy CMP0140 is not set: The return\(\) command checks its arguments\.  Run` `"cmake --help-policy CMP0140" for policy details\.  Use the cmake_policy`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `CMP0140-WARN-result.txt`, `CMP0140-WARN.cmake`. At the suite level it depends on the `return` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0140-WARN-result.txt`, `CMP0140-WARN.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `CMP0140-WARN-result.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
