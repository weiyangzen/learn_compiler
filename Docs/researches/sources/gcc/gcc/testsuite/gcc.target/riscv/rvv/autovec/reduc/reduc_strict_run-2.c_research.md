# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc_strict_run-2.c

## Purpose
This runtime case validates strict floating-point reduction behavior, where GCC must honor ordered accumulation semantics while still using the RVV reduction forms selected by the compile-only companion tests.

## Important APIs/data structures
Functions under test: __attribute__. Macro surface: NROWS, TEST_REDUC_PLUS. File-scope state includes r, expected.

## Control flow
Execution computes the reduction over prepared inputs, compares it against a scalar reference produced under the same source ordering assumptions, and aborts if the strict result changes. Visible structure counts: 4 loop construct(s), 2 conditional construct(s), 0 `goto` use(s). Attributes appear 1 time(s), usually to freeze inlining/cloning and keep the source shape stable for vectorization.

## Dependencies
Includes: reduc_strict-2.c. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
It pairs with `reduc_strict-*` compile files that ask for ordered floating reductions such as `vfredosum.vs`. Runtime confirmation is important because the strictness requirement narrows the set of legal transformations.

## Risks
The primary risk is reassociation: a backend may still vectorize but accidentally relax the required order or precision contract.

## Test/build signals
2 inline dg directive(s) drive harness mode, target gating, and pattern checks. Runtime self-checks use `__builtin_abort` in 1 location(s). Visible size signals: 31 source lines, 4 loop construct(s), 2 conditional construct(s), 1 attribute marker(s).
