# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb2-slow-flash-data-1.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: The option -mslow-flash-data is just for performance tuning, it. It is primarily a compile-time code-generation test for thumb2 slow flash data variant 1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around float, double, byte, short.

## Important APIs/data structures
Locally defined entry points include `testsf`, `testdf`, `testll`, `testchar`, `foo`. Named globals, arrays, or local data anchors include `sf`, `df`, `l`, `p`, `i`, `labelref`, `b`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 1 loop construct(s) to sweep tables, lanes, or vectors through the same primitive and 4 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_cortex_m`, `arm_thumb2_ok`. Build-time tuning is supplied with `"-O2 -mthumb -mslow-flash-data"`. Skip logic is present via `"-mslow-flash-data and -mword-relocations incompatible" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `float`, `double`, `byte`, `short`, `int`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O2 -mthumb -mslow-flash-data"`. `dg-require-effective-target`: `arm_cortex_m`, `arm_thumb2_ok`. `dg-skip-if`: `"-mslow-flash-data and -mword-relocations incompatible" { *-*-*`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "\\.(float|l\\?double|\d?byte|short|int|long|quad|word)\\s+\[^.\]"`.
