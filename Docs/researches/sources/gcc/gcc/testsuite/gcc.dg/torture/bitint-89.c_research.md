# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-89.c

## Purpose
This PR `middle-end/123635` regression uses the `bitintext.h` harness to validate left and right shifts on signed and unsigned 513-bit values, storing results both at width 513 and in widened 513-bit destination groups. It covers fixed shift counts and runtime shift counts.

## Important APIs/Data Structures
Globals `a` through `h` and `i` through `p` are 513-bit signed or unsigned values. `f1` computes shifts by fixed count `23` and variable count `z`; `f2` uses fixed count `67` and another variable `z`. Each result is passed to `BEXTC` immediately after assignment.

## Control Flow
`main` poisons all result globals with alternating byte patterns, calls `f1` with one tuple and `z = 129`, re-poisons the second result set, then calls `f2` with another tuple and `z = 211`.

## Dependencies
The file depends on `bitintext.h`, wide shift lowering, runtime shift counts, and correct sign-propagating right shifts for signed `_BitInt`.

## Integration Points
This joins the extraction harness with wide shift code generation, covering both compile-time and runtime counts and both signed and unsigned operands.

## Risks
Common risks are off-by-one shift masking, logical instead of arithmetic right shifts on signed values, and partial overwrites that leave poison bytes in the result objects.

## Test/Build Signals
Success signal: all `BEXTC` checks in `f1` and `f2` succeed. Build signal: the file is active only when `__BITINT_MAXWIDTH__ >= 1025`.
