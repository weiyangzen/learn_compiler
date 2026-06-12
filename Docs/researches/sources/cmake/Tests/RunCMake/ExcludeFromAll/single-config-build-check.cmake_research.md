# Research: sources/cmake/Tests/RunCMake/ExcludeFromAll/single-config-build-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite checking EXCLUDE_FROM_ALL semantics and generator constraints. Representative cases: ${case}, ${case}-build, error-on-mixed-config.

## Important APIs/Data Structures
- Key CMake commands: `if`, `set`, `elseif`, `else`, `message`, `endif`.
- Important state variables: `should_exist`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `message`, `run_single_config_test`, `include`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExcludeFromAll/single-config.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExcludeFromAll` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
