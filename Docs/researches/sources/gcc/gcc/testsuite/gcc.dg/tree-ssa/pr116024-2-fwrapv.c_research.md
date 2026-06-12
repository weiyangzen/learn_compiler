# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pr116024-2-fwrapv.c

## Purpose
This `compile` GCC tree-SSA regression test tracks PR tree-optimization/116024. It mainly proves that a specific optimization rewrite appears an exact number of times in the selected dump.

## Important APIs/Data Structures
Primary entrypoints are `i3(void)`, `i3a(void)`, `i3b(void)`, `i3c(void)`. Top-level state is minimal; most tests rely on local temporaries so the optimizer can reason over one isolated snippet.

## Control Flow
Control flow is concentrated in `i3`, `i3a`, `i3b`, `i3c`. The source is largely straight-line arithmetic, so any interesting behavior comes from simplification rather than CFG shape.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness through embedded `dg-*` comments. Headers are limited to `<stdint.h>`, `<limits.h>`.

## Integration Points
Integration is through the `gcc.dg/tree-ssa` testsuite lane, so the file is compiled or executed by DejaGnu rather than linked into production GCC code. It exercises optimizer passes under `-O1 -fdump-tree-forwprop1-details -fwrapv`. Success is judged by post-pass tree dump scanning, which couples the test to named dump phases such as `optimized`, `forwprop1`, `vrp1`, `dom2`, or `thread2`.

## Risks
The main maintenance risk is dump fragility: harmless naming or pass-order changes can break `scan-tree-dump*` expectations without a semantic regression.

## Test/Build Signals
Build signal: `compile` with 38 source lines under `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pr116024-2-fwrapv.c`. Primary options: `-O1 -fdump-tree-forwprop1-details -fwrapv`. Validation directives: `{ scan-tree-dump-times "Removing dead stmt:.*? \\+" 4 "forwprop1" }`, `{ scan-tree-dump-times "gimple_simplified to.* >= -2147483638" 1 "forwprop1" }`, `{ scan-tree-dump-times "gimple_simplified to.* >= -2147483628" 1 "forwprop1" }`.
