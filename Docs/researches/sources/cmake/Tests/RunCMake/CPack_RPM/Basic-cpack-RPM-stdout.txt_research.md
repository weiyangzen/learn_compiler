# Research: sources/cmake/Tests/RunCMake/CPack_RPM/Basic-cpack-RPM-stdout.txt

File profile: text fixture; 7 lines / 269 characters.
Suite context: `CPack_RPM`. RunCMake coverage for RPM generation and package verification.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `CPack:`, `Create`, `using`, `Install`, `projects`, `preinstall`, `target`, `for:`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CPack_RPM` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack_RPM` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack_RPM/Basic-cpack-RPM-stdout.txt` is part of the test contract.

## Risks
stdout fixtures can drift if command ordering or formatting changes, even when semantics stay correct.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
