# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-3.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `sum`
- Named structs/types in play: `struct node`

## Control flow
- `sum` (lines 10-18): recurses directly; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-analyzer-call-summaries -Wno-analyzer-too-complex -Wno-analyzer-symbol-too-complex" }`
- Forbidden diagnostics: `infinite recursion`
