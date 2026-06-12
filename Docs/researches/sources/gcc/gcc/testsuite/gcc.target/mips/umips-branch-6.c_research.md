# Research: sources/gcc/gcc/testsuite/gcc.target/mips/umips-branch-6.c

## Purpose
microMIPS code-generation test that verifies instruction selection and encoding constraints for the pattern exercised in umips-branch-6.c.

## Important APIs/data structures
Top-level functions: `foo`.
Builtins or target intrinsics: `__builtin_expect`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Conditional flow appears in `foo`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns. Builtin-driven behavior is exercised through `__builtin_expect`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-mshared -mabi=32 -mmicromips`. Headers pulled in by the test: `branch-helper.h`. Compiler builtins under test: `__builtin_expect`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mshared -mabi=32 -mmicromips`.
- Post-compile validation uses `assembler` x2; `assembler-not` x1. Representative patterns include `cpload`, `jr`, `cprestore`.
