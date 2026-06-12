# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-62.c

## Purpose
This PR `middle-end/114313` regression checks reading a signed 182-bit bit-field declared with `_BitInt(256)` storage inside a struct that also contains a 257-bit anonymous field. The goal is to ensure sign-preserving extraction from wide `_BitInt` bit-fields.

## Important APIs/Data Structures
`struct S { _BitInt(257) : 257; _BitInt(256) b : 182; } s;` is the core data structure. `foo()` simply returns `s.b` as `_BitInt(256)`.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 256`, `main` writes one positive and one negative value into `s.b`, calls `foo()` after each write, and aborts if the returned value differs from the stored logical value.

## Dependencies
The test depends on C23 `_BitInt` bit-field layout and extraction semantics, plus correct sign extension when returning the narrower signed field as a wider `_BitInt(256)`.

## Integration Points
This directly targets front-end layout and middle-end field extraction code. It is especially relevant for targets where wide bit-fields are lowered through helper sequences instead of native instructions.

## Risks
The main failure mode is bad sign extension or incorrect masking of the 182-bit field. Either issue would appear immediately on the negative test case.

## Test/Build Signals
Success signal: both positive and negative round-trips through `foo()` match exactly. Build signal: the struct and checks are guarded by `__BITINT_MAXWIDTH__ >= 256`.
