# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-68.c

## Purpose
This PR `tree-optimization/114433` test checks signed extraction from a 300-bit `_BitInt(511)` bit-field following a left shift. It ensures the compiler preserves the field value before shifting rather than reinterpreting storage incorrectly.

## Important APIs/Data Structures
`struct S { int : 31; _BitInt(511) b : 300; } s;` is the only aggregate. `foo()` returns `s.b << 1` as `_BitInt(511)`.

## Control Flow
`main` stores two different positive literals into `s.b`, calls `foo()` after each assignment, and aborts unless the result exactly matches an explicit cast of the same literal to `_BitInt(511)` followed by `<< 1`.

## Dependencies
The source depends on wide signed `_BitInt` bit-field extraction, left shift semantics, and correct preservation of a 300-bit payload inside a 511-bit type.

## Integration Points
This targets field extraction and shift lowering in the front end and middle end. It is especially relevant when the bit-field spans multiple machine words.

## Risks
Wrong sign extension, masking, or bit offset calculation would make the shifted value diverge from the explicit-cast expression used as the oracle.

## Test/Build Signals
Success signal: both shifted comparisons match. Build signal: the file is active only with `__BITINT_MAXWIDTH__ >= 511`.
