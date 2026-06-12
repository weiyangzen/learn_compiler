# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-loop-2.c

## Purpose
This regression covers infinite-loop detection. Each function is a compact control-flow pattern intended to separate truly non-progressing loops from loops that still might perform useful work.

## Important APIs/data structures
- Defined functions: `not_a_do_while_1`, `not_a_do_while_2`, `not_a_do_while_3`, `not_a_do_while_4`
- Externally modeled APIs/calls: `do_stuff`

## Control flow
- `not_a_do_while_1` (lines 6-12): contains loop-driven path exploration; has conditional branches that split analyzer state.
- `not_a_do_while_2` (lines 14-20): contains loop-driven path exploration; has conditional branches that split analyzer state.
- `not_a_do_while_3` (lines 22-27): contains loop-driven path exploration.
- `not_a_do_while_4` (lines 29-34): contains loop-driven path exploration.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- The file is mainly a compile-time smoke/regression case with no explicit warning annotations.
