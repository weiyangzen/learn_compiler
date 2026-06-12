# Research: sources/cmake/Tests/RunCMake/set_tests_properties/DIRECTORY-invalid-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Error at DIRECTORY-invalid\.cmake:[0-9]+ \(set_tests_properties\):` `Error after keyword "DIRECTORY":` `missing required value`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `DIRECTORY-invalid-result.txt`, `DIRECTORY-invalid.cmake`. At the suite level it depends on the `set_tests_properties` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `DIRECTORY-invalid-result.txt`, `DIRECTORY-invalid.cmake`.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `DIRECTORY-invalid-result.txt`.
