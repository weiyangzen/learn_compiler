# Research: sources/gcc/gcc/testsuite/gcc.target/mips/oddspreg-1.c

## Purpose
Check that we enable odd-numbered single precision registers. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Volatile accesses in `foo` suppress unwanted optimization and keep memory ordering visible in assembly.

## Dependencies
Backend configuration is primarily supplied by `-mabi=32 -modd-spreg -mhard-float`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface.

## Risks
Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mabi=32 -modd-spreg -mhard-float`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
