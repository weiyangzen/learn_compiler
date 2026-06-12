# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_nesting.cc

## Purpose
- Exercises nested diagnostic-note rendering by emitting a fixed two-level tree under one top-level error.
- The output shape is intentionally deterministic so formatters can be regression tested.

## Important APIs/Data Structures
- Important APIs are `auto_diagnostic_group`, `auto_diagnostic_nesting_level`, `error_at`, and `inform`.
- `check_for_named_call` looks for `foo()` as the sole trigger.

## Control Flow
- `plugin_init` registers a GIMPLE pass after `ssa`.
- When `execute` finds `foo`, it emits one `top-level error`, then iterates to emit three child notes and nine grandchild notes under explicit nesting guards.

## Dependencies
- Depends on GIMPLE iteration and the diagnostics nesting helpers.
- Relies on formatter support for grouped diagnostics and nesting-level serialization.

## Integration Points
- Direct producer for the `diagnostic-test-nesting-*` harnesses and the HTML/SARIF validators.
- The loop structure here is mirrored exactly in downstream expectations.

## Risks
- Any change to note ordering or loop structure fails multiple harnesses at once.
- Only one rigid tree shape is covered.

## Test/Build Signals
- Registered after `ssa` with a standard version check.
- Successful behavior is one error plus twelve nested notes in the selected output format.
