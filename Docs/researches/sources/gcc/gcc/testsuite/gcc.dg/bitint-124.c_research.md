# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-124.c

## Purpose
Runtime regression for extracting a signed 135-bit bit-field from an array element through an inline helper.

## Important APIs/Data Structures
`struct A { _BitInt(156) b : 135; };`, inline `foo(struct A *x)` returning `x[1].b`, `bar()` building an array literal with one large negative element, and `main` verifying the result.

## Control Flow
`bar` initializes an array where `a[1].b` is the interesting negative constant and then returns `foo(&a[1])`, causing `foo` to read `x[1].b` from what is originally `a[2]`. `main` checks the extracted value exactly.

## Dependencies
Requires `-O2` and `__BITINT_MAXWIDTH__ >= 156`.

## Integration Points
Exercises array indexing, inline expansion, signed bit-field extraction, and constant initialization for non-byte-sized wide fields.

## Risks
The offset arithmetic plus unusual field width make this a good guard against wrong extraction or sign extension in optimized builds.

## Test/Build Signals
Runtime signal via `__builtin_abort()` on mismatch.
