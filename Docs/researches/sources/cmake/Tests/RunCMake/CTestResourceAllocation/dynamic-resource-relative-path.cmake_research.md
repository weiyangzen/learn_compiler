# Research: sources/cmake/Tests/RunCMake/CTestResourceAllocation/dynamic-resource-relative-path.cmake

## Purpose
File facts: extension `.cmake`, 10 lines, 435 characters, located under `sources/cmake/Tests/RunCMake/CTestResourceAllocation`.
- Defines the CMake-side fixture for the `dynamic-resource-relative-path` case, mainly by registering test entries such as RealTest, GenerateSpecFile.

## Important APIs/Data Structures
- Core CMake commands observed: add_test, set_tests_properties.
- Notable properties/keys manipulated: GENERATED_RESOURCE_SPEC_FILE, FIXTURES_REQUIRED.
- Important variables flowing through the file: CMAKE_COMMAND, CTEST_DYNAMIC_RESOURCE_SPEC_FILE, CMAKE_BINARY_DIR.

## Control Flow
- Execution is mostly linear: it configures test entries, attaches properties/fixtures, and lets CTest consume the generated metadata later.

## Dependencies
- Content references other listed files, including sources/cmake/Tests/RunCMake/CTestResourceAllocation/dynamic-resspec.json, sources/cmake/Tests/RunCMake/CTestResourceAllocation/resspec.json.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Integrates with CTest by registering named tests whose later stdout/stderr/result fixtures are also present in this subset.
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Most assertions are encoded indirectly through properties, so regressions can appear as subtle metadata mismatches rather than obvious syntax failures.

## Test/Build Signals
- Positive test/build signal comes from successful test registration and later CTest execution using the generated case metadata.
