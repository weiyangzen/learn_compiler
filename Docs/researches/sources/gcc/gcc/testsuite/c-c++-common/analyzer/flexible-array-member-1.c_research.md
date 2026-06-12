# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/flexible-array-member-1.c

## Purpose
This file is a focused analyzer diagnostic regression that locks in the warning behavior for a very small source pattern.

## Important APIs/data structures
- Defined functions: `test_const_size`, `test_const_size_oob_1`, `test_const_size_oob_2`, `test_symbolic_size`, `test_symbolic_size_oob`, `test_symbolic_size_with_terminator`, `test_symbolic_size_with_terminator_oob`
- Named structs/types in play: `struct str`
- Externally modeled APIs/calls: `malloc`, `memset`

## Control flow
- `test_const_size` (lines 12-22): acquires resources via `malloc`; has conditional branches that split analyzer state.
- `test_const_size_oob_1` (lines 24-36): acquires resources via `malloc`; has conditional branches that split analyzer state; expects diagnostics including `heap-based buffer overflow`, `'\[^\n\r\]*memset\[^\n\r\]*' writing 10 bytes into a region of size 0 overflows the destination`.
- `test_const_size_oob_2` (lines 38-51): acquires resources via `malloc`; has conditional branches that split analyzer state; expects diagnostics including `heap-based buffer overflow`, `'\[^\n\r\]*memset\[^\n\r\]*' writing 11 bytes into a region of size 10 overflows the destination`.
- `test_symbolic_size` (lines 53-63): acquires resources via `malloc`; has conditional branches that split analyzer state.
- `test_symbolic_size_oob` (lines 65-77): acquires resources via `malloc`; has conditional branches that split analyzer state; expects diagnostics including `heap-based buffer overflow`.
- `test_symbolic_size_with_terminator` (lines 79-90): acquires resources via `malloc`; has conditional branches that split analyzer state.
- `test_symbolic_size_with_terminator_oob` (lines 92-104): acquires resources via `malloc`; has conditional branches that split analyzer state; expects diagnostics including `heap-based buffer overflow`.

## Dependencies
- Headers: `<stdlib.h>`, `<string.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- there are known weak spots recorded with `xfail`, so future fixes may require expectation updates rather than source changes.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib } }`
- Expected warnings: `heap-based buffer overflow`, `'\[^\n\r\]*memset\[^\n\r\]*' writing 10 bytes into a region of size 0 overflows the destination`, `'\[^\n\r\]*memset\[^\n\r\]*' writing 11 bytes into a region of size 10 overflows the destination`
