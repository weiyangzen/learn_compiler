# Research: sources/cmake/Tests/RunCMake/CPack/tests/EXTERNAL/stage_and_package-stdout.txt

File profile: text fixture; 11 lines / 1265 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `status`, `message`, `visible`, `CPack:`, `package:`, `Tests/RunCMake/External/CPack/EXTERNAL-build-stage_and_package-subtest/external-0`, `json`, `generated`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CPack` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack/tests/EXTERNAL/stage_and_package-stdout.txt` is part of the test contract.

## Risks
stdout fixtures can drift if command ordering or formatting changes, even when semantics stay correct.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
