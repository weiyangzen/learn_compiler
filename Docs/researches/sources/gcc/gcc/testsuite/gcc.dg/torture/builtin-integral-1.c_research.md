# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-integral-1.c

## Purpose
Verifies that GCC recognizes integral-valued floating-point expressions and folds truncation/rounding builtins accordingly. The file is a link-only optimizer regression, not a numeric runtime stress test.

## Important APIs/Data Structures
`CHECK_FN` and `CHECK_FN_RET` cover builtin families like `ceil`, `trunc`, `lround`, `llrint`, `lceil`, and related variants. `CHECK_EXPR` feeds integral-valued floating expressions such as casts, `fabs`, comma expressions, and exact arithmetic into `ceill` and `lroundl`. `test(int i1, int i2)` is the central harness.

## Control Flow
`main` calls `test(1, 2)`. Inside `test`, each macro emits `if (...) link_failure(__LINE__)` checks that should fold away completely when the compiler proves the expressions are integral. A surviving unresolved `link_failure` call turns the link step into the oracle.

## Dependencies
The test depends on `-ffinite-math-only`, `-fno-math-errno`, C99 runtime availability, and external `link_failure`. It uses GCC builtin spellings for the rounding functions.

## Integration Points
This case targets constant folding and value-range reasoning in the optimizer. It specifically checks that math builtins are simplified when their arguments are already integral in value, even if their type is floating point.

## Risks
The test relies on optimizer assumptions that are only valid under the supplied floating-point flags. If those flags change meaning, or if the link-only pattern stops reflecting the relevant fold, the oracle can become weaker than intended.

## Test/Build Signals
`dg-do link` plus the skip at `-O0` shows this is an optimization-dependent regression. Success means all `link_failure` references are optimized away and the final link succeeds.
