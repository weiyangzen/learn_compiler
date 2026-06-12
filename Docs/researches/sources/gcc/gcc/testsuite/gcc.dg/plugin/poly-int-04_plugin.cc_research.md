# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-04_plugin.cc

## Purpose
This plugin runs `test_num_coeffs_core<2>()`, validating core behavior for two-coefficient `poly_int` values. It extends the one-coefficient coverage to genuinely polynomial values.

## Important APIs/Data Structures
The operative API is the templated helper `test_num_coeffs_core<2>()` from `poly-int-tests.h`, which in turn relies on `poly_int<2, T>`, traits, comparisons, and arithmetic helpers.

## Control Flow
`plugin_init` executes the test helper at plugin load time and returns if all assertions succeed. There is no other control flow in the plugin.

## Dependencies
The file depends on GCC plugin headers and `poly-int-tests.h`, with compilation at `-O0`. It assumes the internal `poly_int` APIs exposed by the GCC source tree.

## Integration Points
Like the other numbered poly-int plugins, this is meant to be loaded with the trivial `poly-int-test-1.c` driver so the test logic runs during plugin initialization.

## Risks
As internal API tests, these plugins are brittle across refactors of the poly-int subsystem. They also rely on assertion-based failure, which is precise but abrupt.

## Test/Build Signals
Silent completion of `plugin_init` indicates success. Assertion failure indicates a core two-coefficient regression.

