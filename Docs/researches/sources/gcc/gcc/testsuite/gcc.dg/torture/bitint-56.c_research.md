# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-56.c

## Purpose
This PR `tree-optimization/113753` regression checks that `%`, multiplication, and division are combined safely when the modulo is computed in `_BitInt(129)` but returned as `_BitInt(128)`. The expected value matches the raw remainder.

## Important APIs/Data Structures
`foo(unsigned u, unsigned _BitInt(128) a, unsigned _BitInt(128) b)` computes `unsigned _BitInt(129) m = a % b; return u * m / u;`. The widened temporary `m` is the key data item because it prevents accidental narrowing before the multiply/divide sequence.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 129`, `main` calls `foo` once with fixed literals and aborts unless the returned 128-bit value matches the expected constant.

## Dependencies
The file depends on correct modulo lowering, mixed-width arithmetic, and optimizer handling of algebraic cancellations involving `_BitInt`. It uses the standard C23 torture configuration.

## Integration Points
This directly targets tree-optimization logic: `u * m / u` is a tempting simplification, but it is only valid if the compiler preserves width and division semantics correctly.

## Risks
An optimizer that cancels `u` too early, narrows `m` incorrectly, or mishandles the 129-bit temporary will compute a wrong value even though the source looks algebraically simple.

## Test/Build Signals
Success signal: the single comparison in `main` succeeds. Build signal: the whole file is width-gated at 129 bits.
