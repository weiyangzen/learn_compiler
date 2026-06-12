# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb1-far-jump-1.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Check for thumb1 far jump. Shouldn't save lr for small leaf functions. It is primarily a compile-time code-generation test for thumb1 far jump variant 1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around push.

## Important APIs/data structures
Locally defined entry points include `f`, `f2`, `f3`. Named globals, arrays, or local data anchors include `g`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 1 loop construct(s) to sweep tables, lanes, or vectors through the same primitive and 2 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-Os"`. Skip logic is present via `"" { ! { arm_thumb1`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `push`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-options`: `"-Os"`. `dg-skip-if`: `"" { ! { arm_thumb1`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "push.*lr"`.
