# Research: sources/gcc/gcc/testsuite/gcc.target/mips/save-restore-5.c

## Purpose
Check that we don't try to save the same register twice. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.
Builtins or target intrinsics: `__builtin_eh_return`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Builtin-driven behavior is exercised through `__builtin_eh_return`, so control flow is secondary to the required instruction mapping. Volatile accesses in `foo` suppress unwanted optimization and keep memory ordering visible in assembly.

## Dependencies
Backend configuration is primarily supplied by `(-mips16) isa_rev>=1 -mgp32`. Compiler builtins under test: `__builtin_eh_return`. Target-mode helper macros visible in the source: `MIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface.

## Risks
Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `(-mips16) isa_rev>=1 -mgp32`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
