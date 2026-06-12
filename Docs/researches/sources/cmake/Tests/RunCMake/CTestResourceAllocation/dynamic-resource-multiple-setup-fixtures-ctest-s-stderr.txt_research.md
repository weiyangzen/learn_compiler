# Research: sources/cmake/Tests/RunCMake/CTestResourceAllocation/dynamic-resource-multiple-setup-fixtures-ctest-s-stderr.txt

File profile: text fixture; 4 lines / 248 characters.
Suite context: `CTestResourceAllocation`. RunCMake coverage for static and dynamic test resource allocation, fixture ordering, and spec validation.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Test`, `defines`, `GENERATED_RESOURCE_SPEC_FILE`, `must`, `have`, `exactly`, `FIXTURES_SETUP`, `Tests/RunCMake/CTestResourceAllocation/dynamic-resource-multiple-setup-fixtures-ctest-s/test`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CTestResourceAllocation` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CTestResourceAllocation` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CTestResourceAllocation/dynamic-resource-multiple-setup-fixtures-ctest-s-stderr.txt` is part of the test contract.

## Risks
Line-based stderr baselines are sensitive to wording changes across tool versions and platforms. Resource-allocation tests are timing- and environment-sensitive because they coordinate files, locks, and parallel scheduling.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
