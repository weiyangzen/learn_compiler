# Research: sources/cmake/Tests/RunCMake/CTestResourceAllocation/resource-common.cmake

## Purpose
File facts: extension `.cmake`, 23 lines, 973 characters, located under `sources/cmake/Tests/RunCMake/CTestResourceAllocation`.
- Defines the CMake-side fixture for the `resource-common` case, mainly by registering test entries such as ResourceSetup, "${name}".

## Important APIs/Data Structures
- Local functions/macros: setup_resource_tests, add_resource_test, cleanup_resource_tests.
- Core CMake commands observed: function, if, add_test, endif, endfunction, set_property, else, list, set, file.
- Notable properties/keys manipulated: DEPENDS, RESOURCE_GROUPS.
- Important variables flowing through the file: CMAKE_COMMAND, CMAKE_BINARY_DIR, name, CTRESALLOC_COMMAND, sleep_time, proc, RESOURCE_TESTS.

## Control Flow
- Defines helper functions first and then expects callers in the same directory-local subset to invoke them in scenario scripts.
- Execution is mostly linear: it configures test entries, attaches properties/fixtures, and lets CTest consume the generated metadata later.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Integrates with CTest by registering named tests whose later stdout/stderr/result fixtures are also present in this subset.
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Most assertions are encoded indirectly through properties, so regressions can appear as subtle metadata mismatches rather than obvious syntax failures.

## Test/Build Signals
- Positive test/build signal comes from successful test registration and later CTest execution using the generated case metadata.
