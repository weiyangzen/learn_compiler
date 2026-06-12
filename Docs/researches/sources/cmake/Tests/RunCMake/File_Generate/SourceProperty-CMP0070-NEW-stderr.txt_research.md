# Research: sources/cmake/Tests/RunCMake/File_Generate/SourceProperty-CMP0070-NEW-stderr.txt

## Purpose
Captures the expected diagnostic text for the `File_Generate` test case so the RunCMake harness can match failure output precisely.

## Important APIs/Data Structures
The important structure is the diagnostic wording itself: line-oriented error text, often with regex escapes, call-stack frames, and specific missing-argument or policy markers that the harness compares against.

## Control Flow
There is no executable control flow; the harness consumes this text as an oracle when comparing stdout/stderr/result output from a paired test case.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`, paired case file `sources/cmake/Tests/RunCMake/File_Generate/SourceProperty-CMP0070-NEW-result.txt`, paired case file `sources/cmake/Tests/RunCMake/File_Generate/SourceProperty-CMP0070-NEW.cmake`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, matched against emitted stdout/stderr/result text by the RunCMake expectation machinery.

## Risks
Primary risks are diagnostic wording is brittle across policy, platform, or formatting changes.

## Test/Build Signals
## Test/build signals
used as expected stderr for a failing RunCMake case; covered from harness `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`.
