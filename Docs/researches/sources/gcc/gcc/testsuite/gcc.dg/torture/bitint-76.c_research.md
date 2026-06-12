# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-76.c

## Purpose
This PR `tree-optimization/119707` regression checks conversion from signed `_BitInt(129)` to unsigned `_BitInt(255)` before addition into an unsigned `_BitInt(256)` result. Passing `-1` should produce the maximal 255-bit positive value.

## Important APIs/Data Structures
`foo(unsigned _BitInt(256) x, _BitInt(129) y)` returns `x + (unsigned _BitInt(255)) y`. There are no globals or other structures.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 256`, `main` calls `foo(0, -1)` and aborts unless the returned constant equals `0x7fff...ffffuwb` for 255 bits.

## Dependencies
The file depends on explicit cast semantics between signed and unsigned `_BitInt` widths and on ordinary wide addition. No extra options beyond the default runtime test are used.

## Integration Points
This is a tree-optimization regression around cast folding and width extension. It checks that the cast to 255-bit unsigned happens before the final promotion to 256 bits.

## Risks
If the compiler instead converts `-1` directly to 256-bit unsigned or sign-extends first, the result would become all ones in 256 bits rather than the expected 255-bit-max value.

## Test/Build Signals
Success signal: the returned value matches the exact hexadecimal oracle. Build signal: the helper is width-gated at 256 bits.
