# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/sum2s.c

## Purpose
This small runtime test validates the `vec_sum2s` signed-sum builtin on `vector signed int`.

## Important APIs/data structures
- Inputs are `vsia = {-10,1,2,3}` and `vsib = {100,101,102,-103}`.
- Result `vsir` is compared against expected `{0,92,0,-98}`.
- `check(vec_all_eq(...))` is the only validator.

## Control flow
- `test()` initializes inputs and expected output.
- It computes `vsir = vec_sum2s(vsia, vsib)`.
- It checks full-vector equality.

## Dependencies
- Depends on the VMX `vec_sum2s` builtin and the local vector harness.

## Integration points
- Exercises one of the reduction-style arithmetic builtins that can be mis-lowered because it combines partial sums and destination lanes.

## Risks
- Only one operand pattern is used.
- The test does not explore overflow or alternative lane arrangements.

## Test/build signals
- Runtime vector equality check on the `vec_sum2s` result.
