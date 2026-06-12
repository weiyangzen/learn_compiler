# Research: sources/cmake/Tests/RunCMake/install/TARGETS-FILE_RPATH_CHANGE-new_rpath-stderr.txt

## Purpose
This text file is a golden-output fixture. It captures the expected stdout, stderr, config log, or filesystem sentinel content that the corresponding RunCMake case compares against to decide whether behavior regressed.

## Important APIs/Data Structures
The file exposes static expectation data rather than callable APIs. Representative content: `^CMake Warning \(deprecated\) at TARGETS-FILE_RPATH_CHANGE-new_rpath\.cmake:[0-9]+ \(cmake` `The OLD behavior for policy CMP0095 will be removed from a future version` `of CMake\.`.

## Control Flow
There is no executable control flow. The file participates as a static oracle whose line order matters when a test compares actual output against expected output.

## Dependencies
Directly referenced dependencies from the file content are `TARGETS-FILE_RPATH_CHANGE-new_rpath-check.cmake`, `TARGETS-FILE_RPATH_CHANGE-new_rpath.cmake`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-FILE_RPATH_CHANGE-new_rpath-check.cmake`, `TARGETS-FILE_RPATH_CHANGE-new_rpath.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: golden-output fixtures are brittle against harmless formatting or wording changes.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-FILE_RPATH_CHANGE-new_rpath-check.cmake`.
