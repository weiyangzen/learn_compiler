# Research: sources/gcc/gcc/testsuite/gcc.target/arm/symbian2.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Symbian OS requires that builtins not be expanded by default.  Make. It is primarily a compile { target arm*-*-symbianelf*-time code-generation test for symbian2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around strlen.

## Important APIs/data structures
Locally defined entry points include `f`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-O2"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `strlen`.

## Risks
The key regression risk is backend pattern drift around `strlen`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile { target arm*-*-symbianelf*`. `dg-options`: `"-O2"`. `dg-final` checks: 1 directive(s), including `{ scan-assembler "strlen"`.
