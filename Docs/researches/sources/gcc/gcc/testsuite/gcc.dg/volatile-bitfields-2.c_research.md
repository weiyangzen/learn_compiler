# Research: sources/gcc/gcc/testsuite/gcc.dg/volatile-bitfields-2.c

## Purpose
This runtime test verifies that updating one volatile bitfield in a packed `unsigned short` does not corrupt the adjacent volatile bitfield.

## Important APIs/data structures
- `struct thing` declares two separate volatile 8-bit fields `a` and `b`.
- Global `t = {1,2}` is the starting state.
- `main()` writes `t.a = 3` and then checks both fields.

## Control flow
- Perform the volatile bitfield store.
- Read back `t.a` and `t.b`.
- Abort if the updated field is not `3` or the untouched neighbor is not still `2`.

## Dependencies
- Depends on `-fstrict-volatile-bitfields` and the target's bitfield access lowering.

## Integration points
- Complements `volatile-bitfields-1.c` by covering write preservation, not just read correctness.

## Risks
- Only one field order and width pattern is covered.

## Test/build signals
- `dg-do run`.
- `dg-options "-fstrict-volatile-bitfields"`.
- Runtime pass if the adjacent volatile bitfield remains unchanged after the write.
