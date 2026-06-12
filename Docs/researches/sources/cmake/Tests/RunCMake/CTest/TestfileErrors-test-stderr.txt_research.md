# Research: sources/cmake/Tests/RunCMake/CTest/TestfileErrors-test-stderr.txt

File profile: text fixture; 11 lines / 363 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Tests/RunCMake/CTest/TestfileErrors-Script`, `cmake:1`, `message`, `SEND_ERROR`, `Call`, `Stack`, `most`, `recent`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CTest` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CTest` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CTest/TestfileErrors-test-stderr.txt` is part of the test contract.

## Risks
Line-based stderr baselines are sensitive to wording changes across tool versions and platforms.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
