# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/wide-int_plugin.cc

## Purpose
- This file implements a GCC plugin-side self-test for wide-integer arithmetic support. Its purpose is to load into the compiler, exercise selected `double_int` and `wi::` operations at plugin initialization time, and abort immediately if arithmetic semantics differ from the expected edge-case results.

## Important APIs/Data Structures
- `plugin_init` is the GCC plugin entry point; it runs self-check helpers immediately and returns success when no `abort()` triggers.
- `double_int` values model split high/low integer storage so the plugin can verify rounded unsigned division edge cases.
- The `wi::` wide-int helpers (`div_round`, `mod_round`, `umod_trunc`, `smod_trunc`, `lshift`, `uhwi`) are the core API under test.
- `abort()` acts as the assertion mechanism, so any arithmetic mismatch turns plugin loading into a hard failure.

## Control Flow
- Compilation produces a plugin shared object, and GCC calls `plugin_init` when loading it for the associated testcase.
- `plugin_init` executes `test_double_int_round_udiv`, `test_wide_int_round_sdiv`, `test_wide_int_mod_trunc` in sequence; each helper computes edge-case arithmetic and aborts on the first mismatch.
- The pass/fail path is therefore linear: plugin load, helper execution, optional `abort()`, then successful return to the compiler driver.

## Dependencies
- Direct textual dependencies are limited to `config.h`, `gcc-plugin.h`, `system.h`, `coretypes.h`, `tree.h`. Those includes are part of the test contract, but this report does not inspect any unlisted include bodies.
- As a plugin source, it depends on GCC plugin headers and the plugin loading mechanism rather than the ordinary standalone test runner alone.

## Integration Points
- The file integrates with the GCC testsuite through a companion compile testcase that loads the resulting plugin during compilation.
- Inside GCC, the integration surface is `plugin_init`, which is the only symbol the plugin loader needs to invoke the self-checks.

## Risks
- Because the assertions are hard-coded arithmetic identities, any change in wide-int semantics, host-integer assumptions, or plugin API compatibility will cause abrupt plugin-load failure via `abort()`.
- Included helper bodies outside the listed source set are uninspected here, so any subtle behavior delegated into them is a residual uncertainty in this report.

## Test/Build Signals
- No DejaGnu directives were found near the top of the file, so build/test intent must be inferred from the source body alone.
- The source also contains explicit runtime or load-time assertion markers, so execution failure is observable even without external diffing.
- Successful compilation alone is insufficient for this file's role; the real signal is whether plugin loading completes without triggering `abort()` from a self-check.
