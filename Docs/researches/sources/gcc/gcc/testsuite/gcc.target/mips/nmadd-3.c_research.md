# Research: sources/gcc/gcc/testsuite/gcc.target/mips/nmadd-3.c

## Purpose
The same code as nmadd-2.c, but compiled with -fno-finite-math-only. We can't use nmadd and nmsub in that case. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `sub1`, `sub2`, `sub3`, `sub4`.

## Control flow
Top-level flow is split across 4 small function(s): `sub1`, `sub2`, `sub3`, `sub4`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-fno-fast-math -fno-finite-math-only -mmadd4 isa=4 -mhard-float`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-fno-fast-math -fno-finite-math-only -mmadd4 isa=4 -mhard-float`.
- Post-compile validation uses `assembler-not` x2. Representative patterns include `nmadd`, `nmsub`.
