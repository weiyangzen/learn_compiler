# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-unswitch-6.c

## Purpose
This testcase is compiled to probe GCC behavior around `loop-unswitch-6.c`. The loop structure is designed to trigger unswitching and make the optimizer’s handling of invariant predicates observable. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `short a, d;`
- top-level declaration `int b, c;`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- `while` loops contribute CFG shapes that are useful for stressing optimizer reasoning over exits, invariants, or self-modifying alias conditions.
- Explicit labels and `goto` edges are used, so the testcase depends on non-structured control flow remaining analyzable.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -funswitch-loops -g -fdump-tree-unswitch-details" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-additional-options "-fcompare-debug" { target { ! powerpc-ibm-aix* } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "Guard hoisted" 1 "unswitch" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -funswitch-loops -g -fdump-tree-unswitch-details" }`.
- Final scan expectations: `scan-tree-dump-times` matches `Guard hoisted`.
