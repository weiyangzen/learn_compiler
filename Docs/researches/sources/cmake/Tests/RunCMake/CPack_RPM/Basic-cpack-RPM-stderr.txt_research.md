# Research: sources/cmake/Tests/RunCMake/CPack_RPM/Basic-cpack-RPM-stderr.txt

File profile: text fixture; 2 lines / 131 characters.
Suite context: `CPack_RPM`. RunCMake coverage for RPM generation and package verification.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `CPackRPM:`, `Will`, `GENERATED`, `spec`, `file:`, `Tests/RunCMake/CPack_RPM/Basic-build/_CPack_Packages/`, `A-Za-z`, `RPM/SPECS/basic`.

## Control Flow
There is no internal control flow; the file is pure fixture data consumed by another script.

## Dependencies
This fixture depends on the enclosing `CPack_RPM` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack_RPM` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack_RPM/Basic-cpack-RPM-stderr.txt` is part of the test contract.

## Risks
Line-based stderr baselines are sensitive to wording changes across tool versions and platforms.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
