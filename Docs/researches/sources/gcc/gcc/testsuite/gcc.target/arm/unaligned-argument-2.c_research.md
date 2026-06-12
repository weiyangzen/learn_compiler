# Research: sources/gcc/gcc/testsuite/gcc.target/arm/unaligned-argument-2.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for unaligned argument variant 2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around ldrd, strd, stm.

## Important APIs/data structures
Locally defined entry points include `f`. Named globals, arrays, or local data anchors include `f0`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_arm_ok`, `arm_ldrd_strd_ok`. Build-time tuning is supplied with `"-marm -mno-unaligned-access -O3"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `ldrd`, `strd`, `stm`.

## Risks
The key regression risk is backend pattern drift around `ldrd`, `strd`, `stm`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-marm -mno-unaligned-access -O3"`. `dg-require-effective-target`: `arm_arm_ok`, `arm_ldrd_strd_ok`. `dg-final` checks: 3 directive(s), including `{ scan-assembler-times "ldrd" 0`; `{ scan-assembler-times "strd" 0`; `{ scan-assembler-times "stm" 1`.
