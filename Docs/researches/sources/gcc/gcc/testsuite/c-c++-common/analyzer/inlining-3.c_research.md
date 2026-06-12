# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-3.c

## Purpose
Verify that we can reconstruct fndecl and stack depth information after early inlining. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `get_input_file_name`, `test`
- Named structs/types in play: `struct input_file_st`
- Externally modeled APIs/calls: `__builtin_strlen`

## Control flow
- `get_input_file_name` (lines 17-25): has conditional branches that split analyzer state.
- `test` (lines 27-34): calls local helpers `get_input_file_name`; expects diagnostics including `use of NULL`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Depends on analyzer interaction with optimizer and inliner, especially diagnostic path reconstruction after early inlining

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- optimization and early inlining must preserve reconstructed call-stack metadata; regressions often appear as wrong depth/fndecl notes rather than missing core warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O2 -fdiagnostics-show-path-depths" }`
- Expected warnings: `use of NULL`
- Path/event notes: `following 'false' branch \\(when 'inpf' is NULL\\)\\.\\.\\. \\(fndecl 'get_input_file_name', depth 2\\)`, `following 'false' branch \\(when 'inpf' is NULL\\)\\.\\.\\. \\(fndecl 'const char\\* get_input_file_name\\(const input_file\\*\\)', depth 2\\)`, `NULL where non-null expected \\(fndecl 'test', depth 1\\)`, `NULL where non-null expected \\(fndecl 'size_t test\\(const input_file\\*\\)', depth 1\\)`
