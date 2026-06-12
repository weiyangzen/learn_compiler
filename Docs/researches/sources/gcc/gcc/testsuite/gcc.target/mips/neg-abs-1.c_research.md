# Research: sources/gcc/gcc/testsuite/gcc.target/mips/neg-abs-1.c

## Purpose
Make sure that we use abs.fmt and neg.fmt when the signs of NaNs don't matter. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `f1`, `f2`, `d1`, `d2`.
Builtins or target intrinsics: `__builtin_fabs`, `__builtin_fabsf`.

## Control flow
Top-level flow is split across 4 small function(s): `f1`, `f2`, `d1`, `d2`. Builtin-driven behavior is exercised through `__builtin_fabs`, `__builtin_fabsf`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-mhard-float -ffinite-math-only`. Compiler builtins under test: `__builtin_fabs`, `__builtin_fabsf`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mhard-float -ffinite-math-only`.
- Post-compile validation uses `assembler` x4. Representative patterns include `neg.s`, `neg.d`, `abs.s`, `abs.d`.
