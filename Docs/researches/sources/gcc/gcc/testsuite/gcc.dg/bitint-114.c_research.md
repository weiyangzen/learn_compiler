# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-114.c

## Purpose
Checks optimized simplification of `(x << k) / C` for `_BitInt` values when the shift and divisor are algebraically paired.

## Important APIs/Data Structures
Global `_BitInt(255) b` and optional `_BitInt(8192) c`, with functions `foo` and `bar` returning `(value << shift) / constant`.

## Control Flow
Each function is a single return expression; the 8192-bit case is gated by width support.

## Dependencies
Requires `-O2` and a `bitint` target.

## Integration Points
Exercises wide integer arithmetic simplification and lowering at two very different widths.

## Risks
Algebraic transforms can go wrong if they ignore signedness, overflow properties, or target mode limits. The huge-width second case broadens coverage beyond ordinary machine modes.

## Test/Build Signals
Compile-only signal.
