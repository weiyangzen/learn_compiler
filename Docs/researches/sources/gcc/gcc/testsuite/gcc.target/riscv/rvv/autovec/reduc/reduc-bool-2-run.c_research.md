# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc-bool-2-run.c

## Purpose
This runtime file validates boolean reduction semantics for vectorized AND/OR-style loops. It ensures that mask population and final scalar collapse preserve the source truth value.

## Important APIs/data structures
Functions under test: __attribute__, main. File-scope state includes p, r.

## Control flow
The runtime path computes the reduction with the generated or included test function, computes or embeds the expected truth value, and aborts on mismatch. These cases typically mirror compile-only siblings that scan for RVV mask population instructions. Visible structure counts: 7 loop construct(s), 4 conditional construct(s), 0 `goto` use(s). Attributes appear 2 time(s), usually to freeze inlining/cloning and keep the source shape stable for vectorization.

## Dependencies
The source is largely self-contained and relies mainly on the GCC C front end plus the DejaGnu testsuite harness. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
Integration is through the `reduc-bool-*` family: compile files assert vectorization and `vcpop.m` usage, while runtime files confirm that the optimized boolean result still matches the scalar reference on real execution.

## Risks
Boolean reductions are sensitive to predicate inversion, mask-width assumptions, and final compare conventions. A backend can emit vector code but still get the collapsed scalar boolean wrong.

## Test/build signals
2 inline dg directive(s) drive harness mode, target gating, and pattern checks. Runtime self-checks use `__builtin_abort` in 4 location(s). Visible size signals: 49 source lines, 7 loop construct(s), 4 conditional construct(s), 2 attribute marker(s).
