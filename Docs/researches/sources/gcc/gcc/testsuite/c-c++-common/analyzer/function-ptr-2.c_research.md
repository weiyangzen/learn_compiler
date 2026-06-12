# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/function-ptr-2.c

## Purpose
This file checks function-pointer call modeling, especially null targets and partially initialized callback tables. The expected outcomes depend on interprocedural value tracking rather than on direct syntax-only warnings.

## Important APIs/data structures
- Defined functions: `calls_free`, `no_op`, `test_1`, `test_2`
- Analyzer intrinsics: `__analyzer_eval`
- Externally modeled APIs/calls: `free`, `fn_ptr`

## Control flow
- `calls_free` (lines 8-12): releases resources via `free`; expects diagnostics including `double-'free' of 'victim'`.
- `no_op` (lines 15-18): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_1` (lines 20-30): uses `__analyzer_eval` to pin expected lattice facts; expects diagnostics including `TRUE`, `FALSE`.
- `test_2` (lines 35-45): uses `__analyzer_eval` to pin expected lattice facts; expects diagnostics including `TRUE`, `FALSE`.

## Dependencies
- Headers: `<stdlib.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib free" { ! hostedlib } }`
- Expected warnings: `double-'free' of 'victim'`, `TRUE`, `FALSE`
