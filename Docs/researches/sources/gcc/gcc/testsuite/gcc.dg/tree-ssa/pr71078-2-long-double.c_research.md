# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pr71078-2-long-double.c

## Purpose
This `compile` GCC tree-SSA regression test is stored at `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pr71078-2-long-double.c`. It mainly proves that a specific tree dump contains the expected canonical form.

## Important APIs/Data Structures
Primary entrypoints are `f3(long double x)`. Top-level state is minimal; most tests rely on local temporaries so the optimizer can reason over one isolated snippet.

## Control Flow
Control flow is concentrated in `f3`. The source is largely straight-line arithmetic, so any interesting behavior comes from simplification rather than CFG shape.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness through embedded `dg-*` comments. Headers are limited to `<math.h>`.

## Integration Points
Integration is through the `gcc.dg/tree-ssa` testsuite lane, so the file is compiled or executed by DejaGnu rather than linked into production GCC code. It exercises optimizer passes under `-O2 -ffast-math -fdump-tree-forwprop-details`. Success is judged by post-pass tree dump scanning, which couples the test to named dump phases such as `optimized`, `forwprop1`, `vrp1`, `dom2`, or `thread2`. Effective-target gating includes `large_long_double`, `c99_runtime`.

## Risks
The main maintenance risk is dump fragility: harmless naming or pass-order changes can break `scan-tree-dump*` expectations without a semantic regression. Target gating reduces false failures, but backend capability drift can still make the test silently inapplicable on some configurations. Use of `-ffast-math` intentionally narrows semantics, so conclusions should not be generalized to strict IEEE modes.

## Test/Build Signals
Build signal: `compile` with 15 source lines under `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pr71078-2-long-double.c`. Primary options: `-O2 -ffast-math -fdump-tree-forwprop-details`. Target filters: `large_long_double`, `c99_runtime`. Validation directives: `{ scan-tree-dump "__builtin_copysignl" "forwprop1" }`.
