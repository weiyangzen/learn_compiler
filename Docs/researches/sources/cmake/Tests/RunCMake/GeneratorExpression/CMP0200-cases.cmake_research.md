# Research: sources/cmake/Tests/RunCMake/GeneratorExpression/CMP0200-cases.cmake

## Purpose
This scenario script defines the `CMP0200-cases` RunCMake test case. It configures a narrow generator-expression, policy, install, compiler, or platform condition so the harness can validate a single behavior with controlled inputs.

## Important APIs/Data Structures
- Key CMake commands used: `function()`, `add_library()`, `set_target_properties()`, `add_executable()`, `target_compile_definitions()`, `target_link_libraries()`, `endfunction()`.
- Local abstractions: `do_match_config_test`, `do_first_config_test` package repeated harness behavior.

## Control Flow
- The script configures a minimal project state and encodes the scenario-specific action or property query that should succeed, warn, or fail.
- It creates just enough target structure for the targeted generator expression, property, or install behavior to become evaluable.
- Most assertions are embedded by setting target properties or generator expressions whose evaluation path is later checked by the harness or a companion `-check.cmake` file.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.

## Integration Points
- Integrates with a same-stem stdout/stderr/result fixture or check script, and is normally selected by name from the directory’s `RunCMakeTest.cmake` file.

## Risks
- These test-case scripts are intentionally narrow; a small change in target names, policy defaults, or diagnostic wording can flip the expected outcome.

## Test/Build Signals
- Test signal: the scenario’s stem ties it to same-name `-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake` files when those exist.
