# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/EmptyDirCoverage-ctest-stderr.txt

File profile: text fixture; 3 lines / 171 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Cannot`, `find`, `file:`, `Tests/RunCMake/CTestCommandLine/EmptyDirCoverage-ctest-build/DartConfiguration`, `coverage`, `files`, `Ignoring`, `Coverage`.

## Control Flow
There is no internal control flow; the file is pure fixture data consumed by another script.

## Dependencies
This fixture depends on the enclosing `CTestCommandLine` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CTestCommandLine` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CTestCommandLine/EmptyDirCoverage-ctest-stderr.txt` is part of the test contract.

## Risks
Line-based stderr baselines are sensitive to wording changes across tool versions and platforms.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
