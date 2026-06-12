# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-18.c

## Purpose
- Verifies multiplication-heavy expressions over large `_BitInt` values, including mixed-width operands and `__int128`.
- Tests optimizer assumptions around small-value range constraints expressed with `__builtin_unreachable()`.

## Important APIs/Data Structures
- `foo_251`, `bar_251`
- `foo_574`, `bar_574`, `baz_574`
- Static operand tables in `main` provide both inputs and expected outputs.

## Control Flow
- `foo_*` helpers compute affine or bilinear expressions with wide products.
- `bar_251` and `baz_574` first assert a narrow operand range, then perform multiplication under that assumption.
- `main` runs each enabled helper and checks exact wide results.

## Dependencies
- `target { bitint && int32plus }`
- Width guards at 251 and 274 bits, plus optional `__SIZEOF_INT128__`.
- `noipa` blocks aggressive inlining and IPA rewrites.

## Integration Points
- Exercises GCC middle-end simplification of widened multiplies and range-based transformations.
- Connects `_BitInt` arithmetic with standard `int` and `__int128` operands.

## Risks
- Misusing the `__builtin_unreachable()` range facts could fold valid arithmetic incorrectly.
- Sign handling across `_BitInt(231)`, `_BitInt(287)`, and unsigned variants is delicate.
- Large products stress expansion into library calls or multiword sequences.

## Test/Build Signals
- Runtime test under GNU C23 mode.
- Requires `bitint` support and at least 32-bit `int`.
- Expensive optimization and LTO runs may be skipped.
