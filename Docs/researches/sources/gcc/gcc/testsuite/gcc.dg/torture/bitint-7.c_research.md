# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-7.c

## Purpose
This PR `c/102989` file is a patterned regression for shift operations on wide `_BitInt` values. It validates exact results for width groups 135, 512, and 575, covering both variable and fixed shift counts and both unsigned and signed-right-shift interpretations.

## Important APIs/Data Structures
Each width block defines `test<width>(p, q, n1, n2, n3, n4)` and `check<width>()`. The `test` helper fills a 48-element output array with left shifts of unsigned values and right shifts of the same payload reinterpreted as signed `_BitInt`, using both input arrays and embedded literal constants.

## Control Flow
`main` calls `check135`, `check512`, and `check575` when the target width allows it. Each `check` routine prepares a four-element source array, an expected 48-element result table, runs the helper with a chosen set of shift counts, then compares every output slot and aborts on the first mismatch.

## Dependencies
The test depends on C23 `_BitInt`, exact shift semantics for large values, and `noipa` to keep the helper structure intact under optimization. No external headers are referenced.

## Integration Points
This source exercises front-end typing, middle-end fold/combine, and backend shift expansion for values ranging from near-zero shifts to shifts close to the width limit.

## Risks
Likely failure modes are off-by-one shift counts, wrong arithmetic-right-shift behavior for signed casts, and incorrect zeroing when shifts approach the type width. The exact-table comparison makes those errors easy to detect.

## Test/Build Signals
Success signal: all generated shift results match the expected tables and execution reaches `return 0`. Build signal: the three width families are independently gated by `__BITINT_MAXWIDTH__`.
