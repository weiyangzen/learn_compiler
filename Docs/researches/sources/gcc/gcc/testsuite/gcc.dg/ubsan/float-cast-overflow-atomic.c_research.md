# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/float-cast-overflow-atomic.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR sanitizer/69099.

## Important APIs/data structures
Defined functions or entrypoints: `test_div`, `test_mod`, `test_plus`, `test_minus`, `test_lshift`, `test_rshift`, `test_and`, `test_xor`, `test_or`, `main`. Relevant macros: `CMPLX`, `TEST_COMPOUND`, `TEST_COMPOUND_ARITH`, `TEST_COMPOUND_INT`. Builtin interfaces touched: `__builtin_complex`. Important called APIs: `abort`, `exit`, `CMPLX`, `__builtin_complex`, `TEST_COMPOUND`, `_Atomic`, `OP`, `TEST_COMPOUND_ARITH`, `TEST_COMPOUND_INT`, `test_mult`.

## Control flow
The primary definitions are `test_div`, `test_mod`, `test_plus`, `test_minus`, `test_lshift`, `test_rshift`, `test_and`, `test_xor`. `main` is the harness entrypoint. Conditional branches distinguish expected and regressed compiler behavior. Loops are present, keeping values live across iterations and exercising dataflow through backedges. Failure is reported by `abort`/`__builtin_abort`, so runtime mode is self-checking.

## Dependencies
External declarations or helpers: `void abort (void)`, `void exit (int)`. Builtin support relied upon: `__builtin_complex`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Preprocessor-visible hooks include `CMPLX`, `TEST_COMPOUND`, `TEST_COMPOUND_ARITH`, `TEST_COMPOUND_INT`.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle. Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-std=c11 -pedantic-errors -fsanitize=float-cast-overflow"`.
