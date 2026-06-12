# Research: sources/cmake/Tests/RunCMake/FileSet-SOURCES/InstallMissingSetsInterface-stderr.txt

## Purpose
Captures the expected diagnostic text for the `FileSet-SOURCES` test case so the RunCMake harness can match failure output precisely.

## Important APIs/Data Structures
The important structure is the diagnostic wording itself: line-oriented error text, often with regex escapes, call-stack frames, and specific missing-argument or policy markers that the harness compares against.

## Control Flow
There is no executable control flow; the harness consumes this text as an oracle when comparing stdout/stderr/result output from a paired test case.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`, paired case file `sources/cmake/Tests/RunCMake/FileSet-SOURCES/InstallMissingSetsInterface-result.txt`, paired case file `sources/cmake/Tests/RunCMake/FileSet-SOURCES/InstallMissingSetsInterfacePostInstall-stderr.txt`, paired case file `sources/cmake/Tests/RunCMake/FileSet-SOURCES/InstallMissingSetsInterface.cmake`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, matched against emitted stdout/stderr/result text by the RunCMake expectation machinery.

## Risks
Primary risks are diagnostic wording is brittle across policy, platform, or formatting changes.

## Test/Build Signals
## Test/build signals
used as expected stderr for a failing RunCMake case; covered from harness `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`.
