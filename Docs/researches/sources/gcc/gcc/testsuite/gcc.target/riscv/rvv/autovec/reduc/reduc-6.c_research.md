# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc-6.c

## Purpose
This compile-only RVV reduction case is part of the autovec regression matrix for arithmetic, min/max, bitwise, or floating-point folds. It defines one or more scalar recurrence loops that GCC should recognize as reduction opportunities and lower to RVV instructions.

## Important APIs/data structures
The file exposes its test contract mostly through inline `dg-*` directives and local loops rather than a broad API surface.

## Control flow
Most of these files use macros to emit families of reduction functions over several element types. The generated functions initialize an identity or seed value, iterate over `n` or a derived trip count, update the recurrence, and return the folded result; the test then inspects assembler for the expected `vred*` or `vfred*` operations. Visible structure counts: 1 loop construct(s), 0 conditional construct(s), 0 `goto` use(s).

## Dependencies
Includes: reduc-5.c. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
The integration points are the RVV-enabled `dg-additional-options`, included integer typedef headers such as `stdint-gcc.h`, and the `scan-assembler-times` directives that encode the exact vector reduction opcodes GCC is expected to emit.

## Risks
These tests are exposed to both semantic and representation regressions: identity values, signedness, floating-point mode, and backend instruction selection all matter, and a change in any of them can break the intended reduction mapping.

## Test/build signals
3 inline dg directive(s) drive harness mode, target gating, and pattern checks. Visible size signals: 6 source lines, 1 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
