# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/expect-1.c

## Purpose
This file checks whether `__builtin_expect` and `__builtin_expect_with_probability` preserve the same essential nullness reasoning as ordinary conditionals.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`, `test_3`
- Externally modeled APIs/calls: `__builtin_malloc`, `__builtin_expect`, `__builtin_expect_with_probability`

## Control flow
- `test_1` (lines 3-12): acquires resources via `__builtin_malloc`; has conditional branches that split analyzer state.
- `test_2` (lines 14-22): acquires resources via `__builtin_malloc`; has conditional branches that split analyzer state.
- `test_3` (lines 24-32): acquires resources via `__builtin_malloc`; has conditional branches that split analyzer state.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is intentionally small, so even minor modeling changes in the targeted state machine or value-propagation rule can change the observed outcome.

## Test/build signals
- The file is mainly a compile-time smoke/regression case with no explicit warning annotations.
