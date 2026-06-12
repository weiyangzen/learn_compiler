# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-6.c

## Purpose
This PR `c/102989` source is another large data-driven arithmetic regression, covering wider families than `bitint-5.c`: 259, 508, 512, and 575 bits. It validates exact results for arithmetic, bitwise, comparison, and mutation-heavy expressions.

## Important APIs/Data Structures
Each block defines `struct S<width> { unsigned _BitInt(width) c, d; }`, a global `s<width>[2]`, a global accumulator `v<width>`, a `test<width>` function, and a `check<width>` driver. The helper expression mixes `+`, `-`, large left shifts, `|`, `&`, `^`, `~`, unary negation, equality tests, and array element writes.

## Control Flow
`main` conditionally dispatches to `check259`, `check508`, `check512`, and `check575`. Every `check` function feeds two literal datasets into its helper, then verifies the struct fields, status integers, accumulator, and modified array slots against hard-coded expected values, aborting on the first mismatch.

## Dependencies
The file relies on GCC C23 `_BitInt`, DejaGnu runtime control, and `noipa` attributes to keep the helper bodies stable under optimization. It has no external header dependencies.

## Integration Points
This test is part of the general torture-suite coverage for wide `_BitInt` expression lowering. It stresses exactly the kind of mixed-operation SSA simplification that can go wrong in the middle end or helper expansion code.

## Risks
The large widths raise the chance of truncation, incorrect carry propagation, or broken sign/zero handling in shifted intermediates. Since the expected outputs are exact constants, the test is sensitive to even single-bit deviations.

## Test/Build Signals
Success signal: all enabled `check*` functions run without `__builtin_abort()`. Build signal: each width block is independently guarded by `__BITINT_MAXWIDTH__`.
