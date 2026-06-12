# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-05_plugin.cc

## Purpose
This plugin runs `test_num_coeffs_extra<2>()`, covering the expanded two-coefficient poly-int operation suite that supplements the core tests from `poly-int-04_plugin.cc`.

## Important APIs/Data Structures
It depends almost entirely on `poly-int-tests.h`, specifically `test_num_coeffs_extra<2>()` and the underlying `poly_int<2, T>` operations it exercises.

## Control Flow
On plugin initialization, the helper is executed and any failed assertion aborts the compilation. There is no pass registration or event callback involvement.

## Dependencies
The file requires GCC plugin headers, `poly-int-tests.h`, and the internal numeric classes under test. It builds with `-O0`.

## Integration Points
This is another decomposed unit-test shard in the poly-int plugin family, intended to keep each individual plugin small while covering the whole helper suite collectively.

## Risks
Narrowly focused shard tests can miss cross-feature interactions, though they improve fault localization. Internal API churn remains the main maintenance risk.

## Test/Build Signals
Success is silent plugin initialization. Assertion failure in `test_num_coeffs_extra<2>()` is the failure signal.

