# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-pr108475-1.c

## Purpose
Reduced from haproxy-2.7.1: src/tcpcheck.c. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`, `test_3`

## Control flow
- `test_1` (lines 6-19): has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `check of 'p' for NULL after already dereferencing it`.
- `test_2` (lines 21-42): has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `check of 'p' for NULL after already dereferencing it`, `check of 'q' for NULL after already dereferencing it`.
- `test_3` (lines 44-52): has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `check of 'p' for NULL after already dereferencing it`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Forbidden diagnostics: `check of 'p' for NULL after already dereferencing it`, `check of 'q' for NULL after already dereferencing it`
