# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-8.c

## Purpose
This PR `c/102989` file is a patterned regression for relational operators over `_BitInt`. It validates `<`, `<=`, `>`, and `>=` on both unsigned and signed wide integers, with exact expected boolean tables for 135-bit and 192-bit datasets.

## Important APIs/Data Structures
A small helper `foo(int *p)` just stores `1` and is used to prevent over-simplification of some branchy comparisons. `test135` and `test192` each consume unsigned arrays `p`, signed arrays `q`, a result array `r`, and index offsets `i/j/k`, then fill `r` with comparison outcomes against adjacent elements and selected constants.

## Control Flow
`main` conditionally runs `check135` and `check192`. Each check prepares literal source arrays and a 160-element expected result table, calls the matching `test*` helper, then walks the output array and aborts on the first mismatch.

## Dependencies
The file depends on C23 `_BitInt`, branch lowering for wide comparisons, and `noipa` to preserve the shape of the helper code. No external headers are used.

## Integration Points
This source exercises wide comparison lowering in both straight-line expressions and explicit `if` statements, covering signed and unsigned cases near equality boundaries.

## Risks
The main risk is incorrect signedness or comparison-width selection, especially around constants chosen to differ by one or by large power-of-two steps. The dense expected table makes those boundary errors obvious.

## Test/Build Signals
Success signal: every boolean entry in the generated result array matches the oracle table. Build signal: 135-bit and 192-bit sections are guarded separately by `__BITINT_MAXWIDTH__`.
