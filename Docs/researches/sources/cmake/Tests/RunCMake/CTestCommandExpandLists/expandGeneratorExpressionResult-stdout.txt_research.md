# Research: sources/cmake/Tests/RunCMake/CTestCommandExpandLists/expandGeneratorExpressionResult-stdout.txt

File profile: text fixture; 7 lines / 253 characters.
Suite context: `CTestCommandExpandLists`. RunCMake coverage for `COMMAND_EXPAND_LISTS` behavior in `add_test()`.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Test`, `project`, `Tests/RunCMake/CTestCommandExpandLists/expandGeneratorExpressionResult-build`, `Start`, `CommandExpandList`, `Passed`, `tests`, `passed`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CTestCommandExpandLists` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CTestCommandExpandLists` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CTestCommandExpandLists/expandGeneratorExpressionResult-stdout.txt` is part of the test contract.

## Risks
stdout fixtures can drift if command ordering or formatting changes, even when semantics stay correct.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
