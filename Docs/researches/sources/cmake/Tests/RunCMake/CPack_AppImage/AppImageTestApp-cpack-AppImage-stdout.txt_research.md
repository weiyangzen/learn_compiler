# Research: sources/cmake/Tests/RunCMake/CPack_AppImage/AppImageTestApp-cpack-AppImage-stdout.txt

File profile: text fixture; 44 lines / 2364 characters.
Suite context: `CPack_AppImage`. RunCMake coverage for AppImage generator invocation and resulting package checks.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `CPack:`, `Create`, `using`, `AppImage`, `Install`, `projects`, `project:`, `CPackAppImageGenerator`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CPack_AppImage` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack_AppImage` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack_AppImage/AppImageTestApp-cpack-AppImage-stdout.txt` is part of the test contract.

## Risks
stdout fixtures can drift if command ordering or formatting changes, even when semantics stay correct.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
