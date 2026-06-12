# Research: sources/cmake/Tests/RunCMake/GeneratorExpression/NonValidTarget-Fortran_COMPILER_FRONTEND_VARIANT.cmake

## Purpose
This scenario script defines the `NonValidTarget-Fortran_COMPILER_FRONTEND_VARIANT` RunCMake test case. It configures a narrow generator-expression, policy, install, compiler, or platform condition so the harness can validate a single behavior with controlled inputs.

## Important APIs/Data Structures
- Key CMake commands used: `add_custom_command()`, `add_custom_target()`.

## Control Flow
- The script configures a minimal project state and encodes the scenario-specific action or property query that should succeed, warn, or fail.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.
- Tight file-level companions: `sources/cmake/Tests/RunCMake/GeneratorExpression/NonValidTarget-Fortran_COMPILER_FRONTEND_VARIANT-stderr.txt`, `sources/cmake/Tests/RunCMake/GeneratorExpression/NonValidTarget-Fortran_COMPILER_FRONTEND_VARIANT-result.txt`.

## Integration Points
- Integrates with a same-stem stdout/stderr/result fixture or check script, and is normally selected by name from the directory’s `RunCMakeTest.cmake` file.

## Risks
- These test-case scripts are intentionally narrow; a small change in target names, policy defaults, or diagnostic wording can flip the expected outcome.

## Test/Build Signals
- Test signal: the scenario’s stem ties it to same-name `-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake` files when those exist.
