# Research: sources/gcc/gcc/testsuite/gcc.target/arm/stack-protector-7.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: See the comment in stack-protector-5.c.. It is primarily a compile-time code-generation test for stack protector variant 7, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The file also acts as a thin wrapper around shared test content, retargeting that body with ARM or AVR-specific options and final checks.

## Important APIs/data structures
Included headers or shared test bodies are `"stack-protector-5.c"`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_arch_v7a_fp_hard_ok`. Build-time tuning is supplied with `"-fstack-protector-all -Os -mstack-protector-guard=tls -mstack-protector-guard-offset=1296 -mtp=cp15"`, `arm_arch_v7a_fp_hard`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Because the file often wraps shared helper content, its local directives are the integration seam that reuses generic test logic under a different subtarget configuration.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-fstack-protector-all -Os -mstack-protector-guard=tls -mstack-protector-guard-offset=1296 -mtp=cp15"`. `dg-add-options`: `arm_arch_v7a_fp_hard`. `dg-require-effective-target`: `arm_arch_v7a_fp_hard_ok`. `dg-final` checks: 3 directive(s), including `{ scan-assembler-times {\tstr\t`; `{ scan-assembler-times {\tmrc\t`; `{ scan-assembler-times {1296`.
