# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-pr109060-haproxy-cfgparse.c

## Purpose
Reduced from haproxy-2.7.1's cfgparse.c. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `parse_process_number`
- Externally modeled APIs/calls: `strncmp`, `strcmp`, `__ctype_b_loc`, `memprintf`, `str2uic`

## Control flow
- `parse_process_number` (lines 34-94): contains loop-driven path exploration; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `pointer 'dash' is dereferenced here`, `check of 'dash' for NULL after already dereferencing it`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Harness directives: `{ dg-additional-options "-Wno-analyzer-too-complex -Wno-analyzer-symbol-too-complex" }`
- Forbidden diagnostics: `pointer 'dash' is dereferenced here`, `check of 'dash' for NULL after already dereferencing it`
