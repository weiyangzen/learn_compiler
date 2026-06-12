# Research: sources/cmake/Tests/RunCMake/INSTALL_OBJECT_NAME/Consume-GeneratorExpressionContextSensitive.cmake

## Purpose
This consumer-side scenario validates that artifacts produced by the `GeneratorExpressionContextSensitive` install test can be found and used from a downstream project. It exercises exported package metadata rather than only the original producer build.

## Important APIs/Data Structures
- Key CMake commands used: `include()`.

## Control Flow
- The script configures a minimal project state and encodes the scenario-specific action or property query that should succeed, warn, or fail.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.

## Integration Points
- Integrates with a same-stem stdout/stderr/result fixture or check script, and is normally selected by name from the directory’s `RunCMakeTest.cmake` file.
- It also integrates with the producer-side install case through exported package files and `CMAKE_PREFIX_PATH` resolution.

## Risks
- These test-case scripts are intentionally narrow; a small change in target names, policy defaults, or diagnostic wording can flip the expected outcome.

## Test/Build Signals
- Test signal: the scenario’s stem ties it to same-name `-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake` files when those exist.
