# Research: sources/gcc/gcc/testsuite/gcc.dg/void-cast-2.c

## Purpose
This companion warning test checks comma-expression cases that should still produce a warning even when some subexpressions involve casts to `void`.

## Important APIs/data structures
- Globals `a`, `b`, `c`, and `d`.
- `e()` returns `(char)a, b`, which should warn because the left operand has no effect.
- `f()` returns `(a ? (void)b : (void)c), d`, which should also warn.
- Each warning is annotated with `dg-warning`.

## Control flow
- No runtime behavior is relevant.
- The compiler must emit the expected warning text at the marked lines.

## Dependencies
- Depends on `-Wall` diagnostic behavior in the C front end.

## Integration points
- Confirms GCC distinguishes explicit discarded-value cases that suppress warnings from cases that still deserve them.

## Risks
- Warning wording changes can break the test even if the diagnostic intent is preserved.

## Test/build signals
- `dg-do compile`.
- `dg-options "-Wall"`.
- Two explicit `dg-warning` expectations are the pass criterion.
