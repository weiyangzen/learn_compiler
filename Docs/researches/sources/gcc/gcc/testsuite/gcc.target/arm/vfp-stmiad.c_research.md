# Research: sources/gcc/gcc/testsuite/gcc.target/arm/vfp-stmiad.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for vfp stmiad, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around vstmia.64.

## Important APIs/data structures
Locally defined entry points include `foo`. Named globals, arrays, or local data anchors include `c`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 1 loop construct(s) to sweep tables, lanes, or vectors through the same primitive.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_fp_dp_ok`. Build-time tuning is supplied with `"-O2"`, `arm_fp_dp`. Skip logic is present via `"need fp instructions" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `vstmia.64`.

## Risks
The key regression risk is backend pattern drift around `vstmia.64`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O2"`. `dg-add-options`: `arm_fp_dp`. `dg-require-effective-target`: `arm_fp_dp_ok`. `dg-skip-if`: `"need fp instructions" { *-*-*`. `dg-final` checks: 1 directive(s), including `{ scan-assembler "vstmia.64"`.
