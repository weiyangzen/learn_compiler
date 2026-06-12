# Research: sources/gcc/gcc/testsuite/jit.dg/test-signed-char.c
## Purpose
Checks signedness behavior of `GCC_JIT_TYPE_CHAR` by constructing `-2` as a char and casting it back to `int`.

## Important APIs/Data Structures
Uses `gcc_jit_context_new_rvalue_from_int` with `char` type, `gcc_jit_context_new_cast` to `int`, and a single exported function `test_signed_char`.

## Control Flow
`create_code` emits a function returning the casted value of a char initialized to `-2`. `verify_code` resolves the function and expects integer result `-2`.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is a narrow type-semantics test for char signedness and cast behavior in generated code.

## Risks
If libgccjit maps `GCC_JIT_TYPE_CHAR` incorrectly for the target, sign extension would fail and the result would differ. The test is most useful on targets where plain `char` is expected to behave as signed here.

## Test/Build Signals
The runtime signal is exact equality of the returned integer to `-2`.
