# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/movifle.c

## Purpose
This file is a small runtime oracle for conditional-move style selection patterns in `movifle.c`. It verifies that a comparison-based ternary expression returns the right arm across signed, unsigned, integer, or floating variants.

## Important APIs/Data Structures
Important APIs are the selector function(s) `movifle`, `main`; there are usually no external data structures beyond the typedefs that choose the value domain under test. Functions: `movifle`, `main`. Types/aggregates: `int_t`.

## Control Flow
Control flow is intentionally simple: the helper returns `y` or `z` from a ternary operator, and `main` enumerates corner cases around equality, ordering, negative values, or unsigned wrap points.

## Dependencies
This translation unit is mostly self-contained and depends on GCC builtin handling plus the standard headers it includes.

## Integration Points
The integration point is GCC's if-conversion and target conditional-move lowering. The test stays at C level but is meant to stress a backend pattern that should preserve pure expression semantics. Relevant DejaGnu hooks include `dg-do run `.

## Risks
Risk comes from wrong condition-code interpretation, especially across signed versus unsigned or integer versus floating comparisons, where an instruction selection bug can flip only some cases.

## Test/Build Signals
This file is exercised in `run` mode. Signals are runtime return-code checks only; a nonzero `main` indicates the selection semantics changed under optimization.
