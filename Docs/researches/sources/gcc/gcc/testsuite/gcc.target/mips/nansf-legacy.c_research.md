# Research: sources/gcc/gcc/testsuite/gcc.target/mips/nansf-legacy.c

## Purpose
NaN constant encoding test that validates how the selected `-mnan` mode materializes quiet or signaling NaN values in assembly output.

## Important APIs/data structures
Builtins or target intrinsics: `__builtin_nansf`.

## Control flow
There is no substantial runtime control flow; the test is driven by declarations, initializers, or diagnostics that are validated after compilation.

## Dependencies
Backend configuration is primarily supplied by `-mnan=legacy -EB`. Compiler builtins under test: `__builtin_nansf`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mnan=legacy -EB`.
- Post-compile validation uses `assembler` x2. Representative patterns include `nan`, `word`.
