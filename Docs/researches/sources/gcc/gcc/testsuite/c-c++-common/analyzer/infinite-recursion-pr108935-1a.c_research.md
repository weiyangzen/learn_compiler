# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-pr108935-1a.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `ended`, `foo`

## Control flow
- `ended` (lines 6-8): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `foo` (lines 9-17): calls local helpers `ended`; recurses directly; contains loop-driven path exploration; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Forbidden diagnostics: `infinite recursion`
