# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/stl-vsx.c

## Purpose
This VSX-gated test validates `vec_stl` stores for `vector unsigned long long` and `vector double`. It mirrors `st-vsx.c` but uses the `stl` builtin spelling.

## Important APIs/data structures
- Aligned scalar arrays `svul[2]` and `svd[2]`.
- Source vectors `vul = {0,1}` and `vd = {0.0,1.0}`.
- `check_arrays()` loops over both stored scalar elements.

## Control flow
- `test()` stores each vector with `vec_stl`.
- It then calls `check_arrays()` to validate memory contents.
- Success requires both arrays to match the elementwise expectations.

## Dependencies
- Requires VSX target support and the local harness `check`.

## Integration points
- Confirms that the `vec_stl` form is accepted and lowered correctly for VSX vector types.
- Provides parity with the non-`stl` store coverage.

## Risks
- Limited to aligned, zero-offset writes.
- Shares the same target-skip limitations as the other VSX-specific tests.

## Test/build signals
- `dg-skip-if`, `-mvsx`, and `powerpc_vsx` gating.
- Runtime array validation after `vec_stl`.
