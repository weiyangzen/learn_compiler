# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-unswitch-3.c

## Purpose
This testcase is compiled to probe GCC behavior around `loop-unswitch-3.c`. The loop structure is designed to trigger unswitching and make the optimizer’s handling of invariant predicates observable. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- header dependency `stdlib.h`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -funswitch-loops -fdump-tree-unswitch-all" }`, which enables the pass, dump stream, or target mode under test.
- `stdlib.h` provides required declarations or macros used by this translation unit.
- Harness directive `{ dg-final { scan-tree-dump-times "Guard hoisted" 1 "unswitch" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Shared headers are part of the contract, so type and declaration consistency across units is central to the scenario.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -funswitch-loops -fdump-tree-unswitch-all" }`.
- Final scan expectations: `scan-tree-dump-times` matches `Guard hoisted`.
