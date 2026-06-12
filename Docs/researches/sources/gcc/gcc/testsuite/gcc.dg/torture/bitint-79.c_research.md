# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-79.c

## Purpose
This file validates assignment of sums into wide unsigned bit-fields that are one bit narrower than the surrounding type: 254 bits inside 255-bit structs and 2046 bits inside 2047-bit structs. It covers both unsigned and signed source operands.

## Important APIs/Data Structures
There are four helpers for the 255-bit family (`foo255`, `bar255`, `baz255`, `qux255`) and four parallel helpers for the 2047-bit family. Each writes `p->d = x + y` into either `struct S*` or `struct T*`, where `d` is the narrow bit-field under test.

## Control Flow
`main` initializes full struct literals, calls every helper with positive and mixed-sign operands, and after each call checks that untouched fields remain unchanged while `d` contains the exact truncated sum.

## Dependencies
The source depends on `_BitInt` bit-field assignment semantics, signed-to-unsigned conversion when storing into an unsigned field, and correct preservation of neighboring fields.

## Integration Points
This is a strong regression for read-modify-write expansion of wide bit-field stores. It complements the decrement-style coverage in `bitint-66.c` with direct assignment of computed sums.

## Risks
If the compiler writes the entire storage unit incorrectly, uses the wrong truncation width, or mishandles negative sums assigned to unsigned fields, the post-call struct comparisons will fail.

## Test/Build Signals
Success signal: every struct field comparison passes for both width families. Build signal: the 255-bit and 2047-bit sections are gated independently.
