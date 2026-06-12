# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-07_plugin.cc

## Purpose
This final numbered poly-int plugin runs `test_num_coeffs_core<3>()`, extending the core trait and arithmetic coverage to three-coefficient polynomial integers.

## Important APIs/Data Structures
The important interface is `test_num_coeffs_core<3>()` from `poly-int-tests.h`, which exercises `poly_int<3, T>` behavior through shared templated assertions.

## Control Flow
`plugin_init` calls the helper and exits on success. Assertion failure is the only failure path and is intentionally fatal.

## Dependencies
The file depends on GCC plugin headers, `poly-int-tests.h`, and the internal `poly_int` implementation, compiled at `-O0`.

## Integration Points
It completes the set of compact poly-int plugins loaded against the trivial `poly-int-test-1.c` driver.

## Risks
As with the other shards, the main risks are internal API churn and assertion-based abrupt failure. Three-coefficient behavior may also be less frequently exercised elsewhere, making this test valuable but brittle.

## Test/Build Signals
Silent completion of plugin initialization indicates success. Any assertion in the three-coefficient core tests failing is the regression signal.

