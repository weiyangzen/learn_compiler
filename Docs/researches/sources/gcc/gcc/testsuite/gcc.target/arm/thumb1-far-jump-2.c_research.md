# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb1-far-jump-2.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Check for thumb1 far jump. This is the extreme case that far jump. It is primarily a compile-time code-generation test for thumb1 far jump variant 2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around tpush, tbl, far, jump.

## Important APIs/data structures
Locally defined entry points include `GO`. Preprocessor coverage is driven by macros such as `GO`, `GO8`, `GO32`, `GO128`, `GO512`, `GO1018`. Named globals, arrays, or local data anchors include `r4`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable and 1 conditional branch point(s) for result checking or alternate code paths. Macro expansion is used to replicate the same shape across signedness, element widths, or lane variants without changing the backend contract

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-Os"`. Skip logic is present via `"" { ! { arm_thumb1`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `tpush`, `tbl`, `far`, `jump`.

## Risks
The key regression risk is backend pattern drift around `tpush`, `tbl`, `far`, `jump`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-options`: `"-Os"`. `dg-skip-if`: `"" { ! { arm_thumb1`. `dg-final` checks: 2 directive(s), including `{ scan-assembler "\tpush.*lr"`; `{ scan-assembler "\tbl\t\\.L\[0-9\]+\t@far jump"`.
