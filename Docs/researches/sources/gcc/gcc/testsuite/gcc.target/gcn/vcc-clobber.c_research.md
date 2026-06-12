# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/vcc-clobber.c

## Purpose
Test that gcn_expand_scalar_to_vector_address does not clobber VCC. If it does then spills and reloads will be unsafe, leading to unexpected conditional branch behaviour. In practice, `sources/gcc/gcc/testsuite/gcc.target/gcn/vcc-clobber.c` is a runtime GCC testsuite case for the gcn target.

## Important APIs/Data Structures
- Defined functions: `main`.
- GCC attributes affecting ABI or code generation: `vector_size(256`.

## Control Flow
This testcase has executable control flow: entry starts in `main`, and 1 conditional branch point(s). Helper functions compute reference results, invoke target-sensitive operations, and terminate through `abort()` or `__builtin_abort()` if any observation diverges.

## Dependencies
Direct `dg-options`: `"-O2"`. Runtime validation depends on `abort`/`__builtin_abort` as the failure signal.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection.

## Risks
Runtime oracle tests can fail after legitimate backend changes if edge conditions, vector widths, or calling convention details shift without updating the reference calculation. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
