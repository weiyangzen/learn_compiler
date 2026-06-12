# Research: sources/gcc/gcc/testsuite/gcc.target/mips/set-fcsr-2.c

## Purpose
Targeted MIPS backend test for set-fcsr-2.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `foo`.
Builtins or target intrinsics: `__builtin_mips_set_fcsr`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Builtin-driven behavior is exercised through `__builtin_mips_set_fcsr`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-mhard-float (-mips16)`. Compiler builtins under test: `__builtin_mips_set_fcsr`. Target-mode helper macros visible in the source: `MIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mhard-float (-mips16)`.
- Post-compile validation uses `assembler` x2. Representative patterns include `ctc1`.
