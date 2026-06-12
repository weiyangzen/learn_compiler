# Research: sources/cmake/Tests/RunCMake/option/CMP0077-WARN-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `CMake Warning \(policy\) at CMP0077-WARN\.cmake:5 \(option\):` `Policy CMP0077 is not set: option\(\) honors normal variables\.  Run "cmake` `--help-policy CMP0077" for policy details\.  Use the cmake_policy command to`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `CMP0077-WARN.cmake`. At the suite level it depends on the `option` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0077-WARN.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
