# Research: sources/gcc/gcc/testsuite/gcc.target/arm/vnmul-2.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for vnmul variant 2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around vnmul, f64, f32.

## Important APIs/data structures
Locally defined entry points include `foo_d`, `foo_s`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_fp_ok`. Build-time tuning is supplied with `"-O2 -frounding-math"`, `arm_fp`. Skip logic is present via `"need fp instructions" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `vnmul`, `f64`, `f32`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O2 -frounding-math"`. `dg-add-options`: `arm_fp`. `dg-require-effective-target`: `arm_fp_ok`. `dg-skip-if`: `"need fp instructions" { *-*-*`. `dg-final` checks: 2 directive(s), including `{ scan-assembler-not "vnmul\\.f64"`; `{ scan-assembler-not "vnmul\\.f32"`.
