# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/st-vsx.c

## Purpose
This test validates `vec_st` stores for VSX vector element types `vector unsigned long long` and `vector double`.

## Important APIs/data structures
- Two aligned static arrays, `svul[2]` and `svd[2]`, act as store destinations.
- `test()` builds `vector unsigned long long vul = {0,1}` and `vector double vd = {0.0,1.0}`.
- `check_arrays()` verifies the stored scalar elements in memory.

## Control flow
- `test()` executes `vec_st` into the aligned scalar arrays.
- It then calls `check_arrays()`.
- `check_arrays()` loops over the two elements and asserts each matches the expected scalar value.

## Dependencies
- Requires VSX target support via `-mvsx` and `powerpc_vsx`.
- Uses `harness.h` for `check`.

## Integration points
- Extends the normal VMX store coverage into VSX types that share similar builtin spelling but different type support.
- Confirms both memory layout and builtin availability under VSX-enabled compilation.

## Risks
- Only aligned offset-zero stores are covered.
- Skipped on unsupported targets, so failures there will not be surfaced by this test.

## Test/build signals
- Darwin skip, VSX option, and effective-target gate.
- Runtime check loop over stored array contents.
