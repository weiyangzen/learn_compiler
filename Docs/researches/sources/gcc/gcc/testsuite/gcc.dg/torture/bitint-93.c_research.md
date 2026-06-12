# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-93.c

## Purpose
Targets `__builtin_mul_overflow` for signed and unsigned `_BitInt` values at 513-bit and 1025-bit operand widths. The regression checks multiplication-specific overflow lowering and narrowing stores.

## Important APIs/Data Structures
Signed globals `a` through `d` and unsigned globals `e` through `h` are the result slots. `f1`/`f2` perform four multiply-overflow calls on 513-bit operands, while `f3`/`f4` repeat the pattern for 1025-bit operands and store back into the 513-bit globals. `BEXTC` validates each stored object.

## Control Flow
`main` poisons the destination objects, invokes the signed helpers, re-poisons the unsigned ones, and then repeats the sequence for the 1025-bit variants when available. Each helper ORs the builtin overflow flags into `res` and returns it, but the caller ignores that return value.

## Dependencies
The file depends on `_BitInt`, `__builtin_mul_overflow`, `__builtin_memset`, `__BITINT_MAXWIDTH__`, and `../bitintext.h`. It is driven as a runtime C23 torture test.

## Integration Points
This test sits on the path where GCC lowers wide multiplication with explicit overflow detection and destination narrowing. It complements the add/sub overflow tests by stressing a more expensive arithmetic primitive.

## Risks
As with the adjacent overflow tests, explicit validation is strongest for the stored results, not the builtin boolean. Backend bugs in multiplication helpers, sign handling, or narrowing stores are the likely failure modes.

## Test/Build Signals
Success is runtime completion without helper-side failure. Width guards permit the same source to serve both 513-bit-only and 1025-bit-capable targets.
