# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/function-ptr-5.c

## Purpose
This file checks function-pointer call modeling, especially null targets and partially initialized callback tables. The expected outcomes depend on interprocedural value tracking rather than on direct syntax-only warnings.

## Important APIs/data structures
- Defined functions: `calling_null_fn_ptr_1`, `calling_null_fn_ptr_2`, `calling_const_fn_ptr`, `skipping_init`, `test_callbacks`
- Named structs/types in play: `struct callbacks`
- Externally modeled APIs/calls: `void`, `fn_ptr`, `int`, `__builtin_memset`, `on_cleanup`

## Control flow
- `calling_null_fn_ptr_1` (lines 3-7): expects diagnostics including `jump through null pointer`.
- `calling_null_fn_ptr_2` (lines 9-13): expects diagnostics including `jump through null pointer`.
- `calling_const_fn_ptr` (lines 17-21): primarily exercises call modeling for `fn_ptr`.
- `skipping_init` (lines 23-29): has conditional branches that split analyzer state; expects diagnostics including `jump through null pointer`.
- `test_callbacks` (lines 37-42): expects diagnostics including `jump through null pointer`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `jump through null pointer`
- Path/event notes: `branch`
