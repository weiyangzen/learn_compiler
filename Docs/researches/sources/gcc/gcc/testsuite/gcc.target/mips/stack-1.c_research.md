# Research: sources/gcc/gcc/testsuite/gcc.target/mips/stack-1.c

## Purpose
Avoid use of SAVE, RESTORE and JRADDIUSP. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Volatile accesses in `foo` suppress unwanted optimization and keep memory ordering visible in assembly.

## Dependencies
The file depends mainly on the GCC MIPS testsuite harness and on the target options embedded in its DejaGnu directives.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- Post-compile validation uses `assembler` x2; `assembler-not` x1. Representative patterns include `d`, `lw`.
