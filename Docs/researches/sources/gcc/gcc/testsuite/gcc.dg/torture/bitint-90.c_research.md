# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-90.c

## Purpose
Stresses 513-bit signed `_BitInt` multiply, divide, and remainder code generation under `-fwrapv`. The regression is aimed at keeping large-width arithmetic correct when operands are extreme constants.

## Important APIs/Data Structures
Global `_BitInt(513)` slots `a` through `f` capture the six arithmetic results. `f1` is marked `[[gnu::noipa]]` and computes `q * r`, `s * t`, `q / r`, `s / t`, `q % r`, and `s % t`. The included `../bitintext.h` provides `BEXTC`, which is the local verification hook used after each assignment.

## Control Flow
`main` only runs when `__BITINT_MAXWIDTH__ >= 513`. It poisons every global with alternating byte patterns via `__builtin_memset`, calls `f1` with one set of extreme constants, re-poisons the globals, and calls `f1` again with another set. The test passes if the arithmetic and whatever `BEXTC` checks expect both survive execution.

## Dependencies
This file depends on `_BitInt` support, `__BITINT_MAXWIDTH__`, GCC builtins, and the helper macros from `bitintext.h`. DejaGnu drives it as a runtime C23 test with `-pedantic-errors -fwrapv`.

## Integration Points
It targets the wide-integer expansion path shared by the middle end and target arithmetic helpers. The `bitintext.h` include ties the case into the broader `_BitInt` torture infrastructure instead of using explicit local comparison code.

## Risks
Because there is no explicit local expected-value table, the reportable failures are concentrated in `BEXTC` side checks and runtime stability. Bugs around quotient/remainder signs, wide temporary truncation, or wrapv interaction can surface here.

## Test/Build Signals
`dg-do run` requires the executable to complete successfully. The expensive-test skips mean the test is normally suppressed in some common optimization/LTO modes unless the expensive test knob is enabled.
