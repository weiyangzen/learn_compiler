# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-94.c

## Purpose
Replays the `__builtin_mul_overflow` coverage from `bitint-93.c` at 511-bit and 1023-bit widths. The intent is to cover another pair of irregular `_BitInt` sizes for multiplication overflow codegen.

## Important APIs/Data Structures
The destination state is the same eight global `_BitInt` objects used in the other overflow tests. `f1`/`f2` cover 511-bit signed and unsigned multiplication overflow, and `f3`/`f4` extend that to 1023-bit operands with 511-bit destinations. `BEXTC` is used after every store.

## Control Flow
`main` initializes the globals with alternating byte values, calls the helpers with large literals, and relies on `BEXTC` plus clean execution as the oracle. The helper functions return an OR of overflow flags but that return path is not checked by `main`.

## Dependencies
It depends on C23 `_BitInt` support, GCC overflow builtins, `__builtin_memset`, width guards, and `../bitintext.h`.

## Integration Points
This file is part of the compiler’s `_BitInt` multiplication-overflow regression grid. Using 511/1023 bits helps catch bugs tied to bit-count-specific lowering decisions instead of only testing 513/1025.

## Risks
The same limitation remains: the stored result path is well observed, but the builtin boolean is not directly asserted. Miscompilations that only affect the returned overflow flag could escape this specific test.

## Test/Build Signals
The DejaGnu harness treats this as a runtime test gated by `_BitInt` support and expensive-test filters. Width guards control whether the 511-bit tier, the 1023-bit tier, or both execute.
