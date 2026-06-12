# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb2-replicated-constant3.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Ensure negated/inverted replicated constant immediates work.. It is primarily a compile-time code-generation test for thumb2 replicated constant3, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around orn, bic, and.

## Important APIs/data structures
Locally defined entry points include `foo1`, `foo2`, `foo3`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb2_ok`. Build-time tuning is supplied with `"-mthumb -O2"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `orn`, `bic`, `and`.

## Risks
The key regression risk is backend pattern drift around `orn`, `bic`, `and`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-options`: `"-mthumb -O2"`. `dg-require-effective-target`: `arm_thumb2_ok`. `dg-final` checks: 4 directive(s), including `{ scan-assembler "orn.*#255"`; `{ scan-assembler "bic.*#1114129"`; `{ scan-assembler "and.*#-1431655766"`; `{ scan-assembler "bic.*#170"`.
