# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-03_plugin.cc

## Purpose
This plugin runs `test_num_coeffs_extra<1>()`, covering the additional one-coefficient poly-int operations beyond the core set. It complements `poly-int-02_plugin.cc`.

## Important APIs/Data Structures
The central interface is `test_num_coeffs_extra<1>()` from `poly-int-tests.h`. That shared header supplies the templated arithmetic, alignment, and comparison checks instantiated for a one-coefficient type.

## Control Flow
`plugin_init` executes the single helper and returns immediately if all assertions pass. There is no callback registration or pass insertion.

## Dependencies
Dependencies mirror the other poly-int plugins: GCC plugin headers, internal numeric abstractions, and `poly-int-tests.h`, compiled with `-O0`.

## Integration Points
This plugin is another shard of the poly-int unit-style selftest suite, used with the same trivial driver source as the other poly-int plugins.

## Risks
Because it is isolated to extra one-coefficient checks, it will not detect issues in multi-coefficient cases. Assertion semantics also mean any mismatch manifests as an abrupt failure rather than a soft diagnostic.

## Test/Build Signals
Success is no output and no assertion. Any failing check in `test_num_coeffs_extra<1>()` is the build-time signal of regression.

