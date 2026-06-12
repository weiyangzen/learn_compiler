# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_align-4.c

## Purpose
This compile-only regression test checks that GCC warns about semantically invalid `alloc_align` usage rather than accepting it. It covers wrong return types, invalid parameter references, and operands of inappropriate type.

## Important APIs/Data Structures
- `Macro `ALIGN(N)` wrapping `alloc_align (N)`.`
- `Declarations that misuse the attribute on non-pointer returns, out-of-range parameter indexes, wrong operand types, and non-integer parameter types.`
- `A function-pointer return type case included as a documented gray area.`

## Control Flow
The file declares a series of functions with progressively stranger attribute arguments and annotates the expected warning at each declaration. The warnings document the exact rule being enforced: pointer return required, valid parameter index required, and integral alignment parameter required.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It targets the semantic-validation layer for allocator-alignment metadata after the attribute has been parsed. The opening source comment frames the testcase as: PR middle-end/81871 - bogus attribute alloc_align accepted { dg-do compile } { dg-options "-Wall" }.

## Risks
These diagnostics are sensitive to both constant-folding and type-printing behavior. The function-pointer-return case also documents an area where GCC's policy may evolve.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 12 expected warning annotation(s).
