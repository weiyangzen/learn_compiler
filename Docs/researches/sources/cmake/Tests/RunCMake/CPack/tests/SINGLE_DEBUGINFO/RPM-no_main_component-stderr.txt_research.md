# Research: sources/cmake/Tests/RunCMake/CPack/tests/SINGLE_DEBUGINFO/RPM-no_main_component-stderr.txt

File profile: text fixture; 1 lines / 118 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Error:`, `CPACK_RPM_MAIN_COMPONENT`, `mandatory`, `CPACK_RPM_DEBUGINFO_SINGLE_PACKAGE`, `being`.

## Control Flow
There is no internal control flow; the file is pure fixture data consumed by another script.

## Dependencies
This fixture depends on the enclosing `CPack` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack/tests/SINGLE_DEBUGINFO/RPM-no_main_component-stderr.txt` is part of the test contract.

## Risks
Line-based stderr baselines are sensitive to wording changes across tool versions and platforms.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
