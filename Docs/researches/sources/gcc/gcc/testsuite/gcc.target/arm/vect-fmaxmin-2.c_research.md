# Research: sources/gcc/gcc/testsuite/gcc.target/arm/vect-fmaxmin-2.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: NOTE: There are no double precision vector versions of vmaxnm/vminnm.. It is primarily a compile-time code-generation test for vect fmaxmin variant 2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The file also acts as a thin wrapper around shared test content, retargeting that body with ARM or AVR-specific options and final checks.

## Important APIs/data structures
Included headers or shared test bodies are `"fmaxmin.x"`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_arch_v8a_hard_ok`. Build-time tuning is supplied with `"-O2 -ftree-vectorize -funsafe-math-optimizations -fno-inline -save-temps"`, `arm_arch_v8a_hard`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Because the file often wraps shared helper content, its local directives are the integration seam that reuses generic test logic under a different subtarget configuration. Assembler scans tie the source directly to observable backend output such as `vmaxnm.f32`, `vminnm.f32`, `vmaxnm.f64`, `vminnm.f64`.

## Risks
The key regression risk is backend pattern drift around `vmaxnm.f32`, `vminnm.f32`, `vmaxnm.f64`, `vminnm.f64`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O2 -ftree-vectorize -funsafe-math-optimizations -fno-inline -save-temps"`. `dg-add-options`: `arm_arch_v8a_hard`. `dg-require-effective-target`: `arm_arch_v8a_hard_ok`. `dg-final` checks: 4 directive(s), including `{ scan-assembler-times "vmaxnm.f32\tq\[0-9\]+, q\[0-9\]+, q\[0-9\]+" 1`; `{ scan-assembler-times "vminnm.f32\tq\[0-9\]+, q\[0-9\]+, q\[0-9\]+" 1`; `{ scan-assembler-times "vmaxnm.f64\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1`; `{ scan-assembler-times "vminnm.f64\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1`.
