# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-81.c

## Purpose
This file tests stores into a 1984-bit bit-field inside a 2048-bit struct using source operands of several widths: 1024, 1920, 1900, and 1856 bits, each in signed and unsigned forms. It checks both truncation and preservation of neighboring 17-bit and 47-bit fields.

## Important APIs/Data Structures
`struct S { unsigned _BitInt(2048) a : 2048, b : 2048, c : 17, d : 1984, e : 47; };` is the core structure. Eight helpers (`foo`, `bar`, `baz`, `qux`, `corge`, `garply`, `freddy`, `waldo`) each assign `x + y` into `p->d`.

## Control Flow
`main` repeatedly resets struct `a`, toggles `c` and `e` between zero and all-ones patterns, invokes each helper with a specific operand-width pair, and aborts unless `d` equals the expected truncated sum and the surrounding fields retain their prior values.

## Dependencies
The file depends on very wide `_BitInt` bit-field assignment semantics, mixed-width addition, and preserving unrelated fields during partial-width stores.

## Integration Points
This is a comprehensive store-lowering regression for wide bit-fields, extending the patterns from `bitint-79.c` and `bitint-80.c` to a single much larger container and multiple source widths.

## Risks
The main risks are choosing the wrong common type before addition, truncating at the wrong width on store, or clobbering `c`/`e` while updating `d`.

## Test/Build Signals
Success signal: every helper call leaves the struct in the expected state. Build signal: the whole source is gated behind `__BITINT_MAXWIDTH__ >= 2048`.
