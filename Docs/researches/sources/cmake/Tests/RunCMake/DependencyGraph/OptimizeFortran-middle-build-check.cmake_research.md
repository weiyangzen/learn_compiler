# Research: sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortran-middle-build-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- Key CMake commands: `include`, `check_files`.
- Embedded file/fixture references: `/target_files.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${RunCMake_TEST_BINARY_DIR}/target_files.cmake`.
- Touches sibling fixtures or expected-output files: `/target_files.cmake`.
- Depends on suite-level command patterns such as `include`, `set`, `add_library`, `if`, `endif`, `check_files`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortran-middle-build-stderr.txt`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortran-middle.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `DependencyGraph` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (/target_files.cmake) show which generated or source artifacts the test expects to exist.
