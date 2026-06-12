# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/vsums.c

## Purpose
This runtime test validates the `vec_sums` builtin on signed int vectors.

## Important APIs/data structures
- Inputs `va = {-7,11,-13,17}` and `vb = {0,0,0,128}`.
- Expected output `evd = {0,0,0,136}`.
- `vec_sums` computes the reduction-style sum into the destination vector.

## Control flow
- `test()` computes `vd = vec_sums(va, vb)`.
- It checks full-vector equality between `vd` and `evd`.

## Dependencies
- Depends on VMX `vec_sums` lowering and the local harness.

## Integration points
- Covers another reduction-like arithmetic builtin complementary to `sum2s.c`.

## Risks
- Single operand pair only; no overflow or alternative lane scenarios.

## Test/build signals
- Runtime equality check labeled `"sums"`.
