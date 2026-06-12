# Research: sources/cmake/Tests/RunCMake/list/TRANSFORM-Selector-PREDICATE-UnknownFunction-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Error at TRANSFORM-Selector-PREDICATE-UnknownFunction\.cmake:2 \(list\):` `list sub-command TRANSFORM, selector PREDICATE: unknown function` `"no_such_function"\.`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `TRANSFORM-Selector-PREDICATE-UnknownFunction-result.txt`, `TRANSFORM-Selector-PREDICATE-UnknownFunction.cmake`. At the suite level it depends on the `list` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TRANSFORM-Selector-PREDICATE-UnknownFunction-result.txt`, `TRANSFORM-Selector-PREDICATE-UnknownFunction.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `TRANSFORM-Selector-PREDICATE-UnknownFunction-result.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
