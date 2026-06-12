# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-5.c

## Purpose
This PR `c/102989` file is a large data-driven runtime regression for wide `_BitInt` arithmetic and bitwise operations. It validates exact results for four width families: 135, 192, 255, and 256 bits.

## Important APIs/Data Structures
Each width block defines `struct S<width> { unsigned _BitInt(width) c, d; }`, a global two-element array `s<width>`, a global accumulator `v<width>`, a `test<width>` helper, and a `check<width>` driver. The helpers mix addition, subtraction, left shifts, bitwise `|`, `&`, `^`, unary `~`, and unary negation, and they write status bits through an `int j[2]` buffer.

## Control Flow
`main` conditionally calls `check135`, `check192`, `check255`, and `check256` based on `__BITINT_MAXWIDTH__`. Each `check` function runs two carefully chosen datasets through its `test` helper, then compares every observable result (`s*.c`, `s*.d`, `j[]`, `v*`, and selected mutated array elements) against hard-coded expected constants, aborting on any mismatch.

## Dependencies
The source depends on GCC C23 `_BitInt`, DejaGnu runtime directives, and `__attribute__((noipa))` to keep the helpers visible to optimization without interprocedural rewriting. No external headers are used.

## Integration Points
This test feeds the front end, constant folder, and arithmetic lowering paths with wide-value expressions that resemble generic SSA optimization workloads. The per-width duplication broadens coverage without needing target-specific code.

## Risks
The main risk is silent miscompilation of wide arithmetic when expressions mix different shifts, complements, equality checks, and array side effects. Because the expected values are exact literals, even a one-bit error or wrong sign/zero extension is caught immediately.

## Test/Build Signals
Success signal: all enabled `check*` functions complete without `__builtin_abort()`. Build signal: each block disappears cleanly when the target maximum `_BitInt` width is below that block’s requirement.
