# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-unswitch-14.c

## Purpose
This testcase is compiled to probe GCC behavior around `loop-unswitch-14.c`. The loop structure is designed to trigger unswitching and make the optimizer’s handling of invariant predicates observable. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- function `__attribute__((noipa)) foo(double *a, double *b, double *c, double *d, double *r, int size, int order)`
- top-level declaration `double aa[N], bb[N], cc[N], dd[N], rr[N];`
- GCC attribute usage `__attribute__((noipa))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- A `switch` dispatch creates distinct control-flow regions, which matters for CFG-sensitive transforms and parser edge cases.
- The executed path uses GCC builtins `__builtin_unreachable`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -funswitch-loops -fdump-tree-unswitch-optimized --param=max-unswitch-insns=1000" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-require-effective-target size32plus }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "unswitching loop . on .switch. with condition: order.* <= 0" 1 "unswitch" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "unswitching loop . on .switch. with condition: order.* == 0" 1 "unswitch" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "unswitching loop . on .switch. with condition: order.* == 1" 1 "unswitch" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "unswitching loop . on .switch. with condition: order.* == 2" 1 "unswitch" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "unswitching loop . on .switch. with condition: order.* == 3" 1 "unswitch" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -funswitch-loops -fdump-tree-unswitch-optimized --param=max-unswitch-insns=1000" }`.
- Final scan expectations: `scan-tree-dump-times` matches `unswitching loop . on .switch. with condition: order.* <= 0`; `scan-tree-dump-times` matches `unswitching loop . on .switch. with condition: order.* == 0`; `scan-tree-dump-times` matches `unswitching loop . on .switch. with condition: order.* == 1`; `scan-tree-dump-times` matches `unswitching loop . on .switch. with condition: order.* == 2`; `scan-tree-dump-times` matches `unswitching loop . on .switch. with condition: order.* == 3`.
