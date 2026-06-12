# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-02_plugin.cc

## Purpose
This plugin isolates `test_num_coeffs_core<1>()` from the shared poly-int test header. It verifies the core one-coefficient traits and operations for the `poly_int` machinery.

## Important APIs/Data Structures
`plugin_init` is the only local function and calls `test_num_coeffs_core<1>()`. The substantive APIs live in `poly-int-tests.h`, especially `poly_int_traits`, arithmetic helpers, and related assertions instantiated for one coefficient.

## Control Flow
Plugin load triggers `plugin_init`, which runs the single templated test function and returns. Assertion failures are fatal and constitute test failure.

## Dependencies
The file depends on GCC plugin headers, `poly-int-tests.h`, and the internal `poly_int` implementation. It is compiled with `-O0`.

## Integration Points
It is one slice of a multi-plugin decomposition that keeps individual test binaries smaller while still covering the broader poly-int helper suite.

## Risks
Coverage is narrow by design, so failures localize well but do not say anything about higher-coefficient cases. As with the other poly-int plugins, lack of version checks ties it closely to current GCC internals.

## Test/Build Signals
Silent plugin load is success. Any `gcc_assert` failure from the instantiated test marks the regression.

