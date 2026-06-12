# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test1b-stderr.txt

## Purpose
This stderr fixture captures a property probe followed by an expected configure/generate failure for `CMP0163-WARN-Test1b-stderr.txt`. The file first locks in the observed `GENERATED`-related property value (`NOTFOUND`), then matches the downstream `target_sources()` error for a missing generated file.

## Important APIs/Data Structures
Regex-escaped property output (`prop: ...`), CMake stack traces, `target_sources()` diagnostics, and build-directory path fragments. The important data structure is the ordered stderr transcript itself, represented as regex-escaped lines rather than executable code.

## Control Flow
The expected output sequence is: print the probed property value, emit 1 `Cannot find source file` diagnostic(s), show the include stack, and end with the generate-step failure marker.

## Dependencies
It depends on the shared common test emitting the property line before the missing-file error, and on the build tree layout embedding the generated path in a stable enough form to regex-match.

## Integration Points
It is paired with CMP0163-WARN-Test1b-result.txt, CMP0163-WARN-Test1b.cmake and serves as the golden stderr oracle for that policy cell.

## Risks
These expectations are brittle to wording changes in CMake diagnostics and to path layout refactors in the test build directory. The property value also makes hidden policy behavior part of the contract.

## Test/Build Signals
The file encodes a negative configure-time path: property observation `NOTFOUND`, missing-source error count 1, and generate-step failure marker present.
