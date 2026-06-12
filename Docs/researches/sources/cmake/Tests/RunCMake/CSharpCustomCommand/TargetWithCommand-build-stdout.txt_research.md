# Research: sources/cmake/Tests/RunCMake/CSharpCustomCommand/TargetWithCommand-build-stdout.txt

File profile: text fixture; 1 lines / 33 characters.
Suite context: `CSharpCustomCommand`. RunCMake coverage for custom commands and outputs in C# targets.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Custom`, `target`, `CSharp`, `source`.

## Control Flow
There is no internal control flow; the file is pure fixture data consumed by another script.

## Dependencies
This fixture depends on the enclosing `CSharpCustomCommand` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CSharpCustomCommand` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CSharpCustomCommand/TargetWithCommand-build-stdout.txt` is part of the test contract.

## Risks
stdout fixtures can drift if command ordering or formatting changes, even when semantics stay correct.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
