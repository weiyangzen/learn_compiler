# Research: sources/cmake/Tests/RunCMake/install/TARGETS-ImportedGlobal-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Error at TARGETS-ImportedGlobal\.cmake:[0-9]+ \(install\):` `install TARGETS given target "imported_global" which does not exist\.` `Call Stack \(most recent call first\):`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `TARGETS-ImportedGlobal-result.txt`, `TARGETS-ImportedGlobal.cmake`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-ImportedGlobal-result.txt`, `TARGETS-ImportedGlobal.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
expected output captured by `TARGETS-ImportedGlobal-result.txt`.
