# Research: sources/cmake/Tests/RunCMake/CPack/tests/SUPPLEMENTS/test_supplements.spec

File profile: RPM spec fixture; 22 lines / 317 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This RPM spec fixture captures the generator output shape that the test wants to preserve. The verifier compares generated metadata against it to catch regressions.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `spec`, `file`, `used`, `check`, `provided`, `version`, `rpmbuild`, `supports`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CPack` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack/tests/SUPPLEMENTS/test_supplements.spec` is part of the test contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
The signal is metadata parity between generated RPM contents and the spec-oriented expectation captured here.
