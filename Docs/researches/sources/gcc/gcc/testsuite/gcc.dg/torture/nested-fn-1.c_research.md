# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/nested-fn-1.c

## Purpose
This file is a nested-function emission regression test in GCC's `gcc.dg/torture` testsuite. It is exercised in `compile` mode. It compiles nested inline functions and uses an assembler scan to prove that only the semantically required nested bodies are emitted.

## Important APIs/data structures
Defined entrypoints/helpers: fn1, fn2, fn3, should_appear1, fn4, should_not_appear3, fn5, should_appear2. Compiler attributes in play: always_inline. Builtin interfaces exercised: __builtin_alloca. Important called APIs: should_not_appear1, should_not_appear2, check, __builtin_alloca.

## Control flow
The main definitions are fn1, fn2, fn3, should_appear1, fn4, should_not_appear3, fn5, should_appear2.

## Dependencies
External symbols or helpers: void check (void *p). Builtin use: __builtin_alloca. Execution is gated on target capabilities such as trampolines.

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments. Its pass condition is successful compilation, often combined with target filters or post-assembly checks. The harness integration comes from standalone compilation rather than from a full self-contained executable entrypoint.

## Risks
Attribute-sensitive behavior is central here; changes in how GCC interprets always_inline could invalidate the regression signal. Builtin expansion and optimizer folding are part of the surface area, so backend or middle-end rewrites can change the observed behavior.

## Test/build signals
Key DejaGnu/build signals are `dg-do`: compile; `dg-options`: -g0; `dg-require-effective-target`: trampolines.
