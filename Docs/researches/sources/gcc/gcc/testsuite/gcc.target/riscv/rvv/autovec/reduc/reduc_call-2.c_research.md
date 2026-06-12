# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc_call-2.c

## Purpose
This compile-only reduction case exercises vectorization when the reduction kernel is wrapped in or interacts with helper calls instead of being a completely bare loop. It checks that the vectorizer still recognizes the reduction idiom in the surrounding context.

## Important APIs/data structures
The file exposes its test contract mostly through inline `dg-*` directives and local loops rather than a broad API surface.

## Control flow
Control flow is centered on a counted reduction loop but with extra call boundaries or helper structure that can obstruct recognition. The test remains compile-only and uses dump or assembly expectations to capture whether GCC sees through that shape. Visible structure counts: 1 loop construct(s), 0 conditional construct(s), 0 `goto` use(s).

## Dependencies
Includes: reduc_call-1.c. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
These files sit between pure macro-generated reduction loops and more realistic call-containing code, giving the RVV vectorizer a regression target for inlining, IPA, and loop analysis interactions.

## Risks
Any change in inlining decisions or call-side effect modeling can suppress vectorization and make these tests fail without changing loop semantics.

## Test/build signals
6 inline dg directive(s) drive harness mode, target gating, and pattern checks. Visible size signals: 10 source lines, 1 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
