# Research: sources/gcc/config/bootstrap-debug-ckovw.mk

## Purpose
`bootstrap-debug-ckovw.mk` is an auxiliary bootstrap fragment that warns when `-fcompare-debug` has not been overridden as expected in full compare-debug configurations.

## Important APIs/data structures
Its main data structure is `FORCE_COMPARE_DEBUG`, which exports `GCC_COMPARE_DEBUG` with a default sentinel value. It appends that export block to `POSTSTAGE1_HOST_EXPORTS` and `BASE_TARGET_EXPORTS`.

## Control flow
When included, the fragment does not add compiler flags directly. Instead it arranges environment exports so host and target build steps inherit a diagnostic value for `GCC_COMPARE_DEBUG`, allowing missing `-fcompare-debug` propagation to surface as a simple warning.

## Dependencies
It depends on make export variables and GCC's consumption of the `GCC_COMPARE_DEBUG` environment variable.

## Integration points
The comments say it is intended to be combined with `bootstrap-debug-lean` and `bootstrap-debug-lib` during a full bootstrap.

## Risks
Because it only injects environment state, its usefulness depends on other build pieces honoring `GCC_COMPARE_DEBUG`. Misordered include fragments could weaken the warning mechanism.

## Test/build signals
Signals are exported environment settings in bootstrap commands and warning behavior when compare-debug flags were not properly supplied.
