# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc_run-2.c

## Purpose
This runtime reduction test checks that a vectorized RVV reduction returns the same value as a straightforward scalar fold for the instantiated operation family.

## Important APIs/data structures
Functions under test: main. Macro surface: NROWS, CMP__Float16, CMP_float, CMP_double, CMP_int8_t, CMP_int16_t, CMP_int32_t, CMP_int64_t. File-scope state includes r, r2.

## Control flow
The file usually includes a compile-only sibling to reuse the generated reduction functions, then builds deterministic input data, computes the function under test, recomputes the scalar reference in-place, and aborts on any mismatch. Visible structure counts: 10 loop construct(s), 5 conditional construct(s), 0 `goto` use(s).

## Dependencies
Includes: reduc-2.c. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
It integrates with the `reduc-*` compile family by reusing the exact source kernels whose assembly was previously scanned for `vred*` or `vfred*` instructions. This keeps semantics and code-shape expectations attached to the same loop body.

## Risks
Potential failures include incorrect identity initialization, signed/unsigned mix-ups, floating reduction corner cases, and final scalar extraction errors after an otherwise valid vector reduction.

## Test/build signals
2 inline dg directive(s) drive harness mode, target gating, and pattern checks. Runtime self-checks use `__builtin_abort` in 3 location(s). Visible size signals: 79 source lines, 10 loop construct(s), 5 conditional construct(s), 0 attribute marker(s).
