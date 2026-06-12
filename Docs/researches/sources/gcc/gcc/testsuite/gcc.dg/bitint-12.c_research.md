# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-12.c

## Purpose
Validates that GNU inline assembly constraints accept `_BitInt` operands and large `_BitInt` literals at several widths.

## Important APIs/Data Structures
Functions `foo`, `bar`, and `baz` each bind `_BitInt` values to inline asm operands using constraints like `"=r"`, `"=g"`, and `"g"`. Each also passes a large `_BitInt` literal as an asm input operand.

## Control Flow
Each function declares a temporary result, emits one inline asm statement, and returns the output operand. Optional functions are gated by `__BITINT_MAXWIDTH__`.

## Dependencies
Requires `-O2 -std=gnu23 -w` and the `bitint` target.

## Integration Points
Exercises frontend operand typing for GNU asm, constraint selection for nonstandard integer modes, and constant materialization of wide asm operands.

## Risks
Asm paths are target-sensitive; a backend that mishandles wide scalar modes or operand classes can fail only at certain widths or constraints.

## Test/Build Signals
Compile-only signal. Success means GCC accepts the asm blocks and assigns valid modes to their operands.
