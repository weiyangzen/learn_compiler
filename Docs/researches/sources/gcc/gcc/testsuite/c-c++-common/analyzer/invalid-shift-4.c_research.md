# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/invalid-shift-4.c

## Purpose
This file checks invalid shift-count diagnostics. The interesting part is not the shift itself but the propagation of a bad count across calls or constants into the operation site.

## Important APIs/data structures
- Defined functions: `do_shift`, `test`

## Control flow
- `do_shift` (lines 1-5): expects diagnostics including `Wanalyzer-shift-count-negative`.
- `test` (lines 7-12): calls local helpers `do_shift`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `Wanalyzer-shift-count-negative`
- Path/event notes: `34: entry to 'do_shift' with problematic value from \\\(2\\\) for 'bits'`, `\\\(2\\\) value originates here`, `\\\(3\\\) passing problematic value from \\\(2\\\) from 'test' to 'do_shift' via parameter 2`
