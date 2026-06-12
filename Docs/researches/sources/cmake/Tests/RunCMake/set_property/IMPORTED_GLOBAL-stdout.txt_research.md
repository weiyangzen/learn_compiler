# Research: sources/cmake/Tests/RunCMake/set_property/IMPORTED_GLOBAL-stdout.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `-- ImportedGlobalTarget: Target IMPORTED_GLOBAL is 'TRUE'` `-- ImportedGlobalTarget: Target IMPORTED_GLOBAL is 'TRUE'` `-- ImportedGlobalTarget: Target IMPORTED_GLOBAL is 'TRUE'`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `IMPORTED_GLOBAL-result.txt`, `IMPORTED_GLOBAL-stderr.txt`, `IMPORTED_GLOBAL.cmake`. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `IMPORTED_GLOBAL-result.txt`, `IMPORTED_GLOBAL-stderr.txt`, `IMPORTED_GLOBAL.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `IMPORTED_GLOBAL-result.txt`; expected output captured by `IMPORTED_GLOBAL-stderr.txt`; suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
