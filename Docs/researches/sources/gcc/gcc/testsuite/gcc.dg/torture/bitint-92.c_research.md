# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-92.c

## Purpose
Provides the same overflow-builtin coverage pattern as `bitint-91.c`, but for 511-bit and 1023-bit widths. It broadens coverage to non power-of-two-minus-one widths that often stress different lowering and storage paths.

## Important APIs/Data Structures
Globals `a` through `h` mirror the signed/unsigned destination layout from `bitint-91.c`. `f1`/`f2` invoke `__builtin_add_overflow` and `__builtin_sub_overflow` on 511-bit operands, while `f3`/`f4` use 1023-bit operands and still store into the 511-bit globals. `BEXTC` from `bitintext.h` is applied after each store.

## Control Flow
`main` initializes the globals with recognizable byte patterns, runs the signed helpers first and the unsigned helpers second for each supported width tier, and relies on execution plus `BEXTC` side checks as the oracle. Like `bitint-91.c`, the helper return values are computed but ignored by the caller.

## Dependencies
The file depends on C23 `_BitInt`, GCC overflow builtins, `__builtin_memset`, and `../bitintext.h`. Width guards use `__BITINT_MAXWIDTH__ >= 511` and `>= 1023`.

## Integration Points
This is part of the `_BitInt` torture matrix for GCC’s middle end and target expansion. It complements the 513/1025-width case by exercising adjacent widths where sign bits and storage boundaries move.

## Risks
The same observability gap applies here: wrong builtin boolean results are not directly asserted. The test is strongest at catching mis-stores, wrong truncation, or representation corruption that `BEXTC` can see.

## Test/Build Signals
`dg-do run` requires successful execution. Expensive-test skips mirror the neighboring `_BitInt` runtime cases to keep long-running torture permutations bounded.
