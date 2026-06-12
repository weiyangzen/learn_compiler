# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-48.c

## Purpose
This PR `tree-optimization/113370` test verifies arithmetic right-shift behavior for a very wide signed `_BitInt(255)` value. Its core check is that shifting `-3` right by `51` preserves the sign and yields `-1`.

## Important APIs/Data Structures
The key function is `foo(int s)`, which computes `-(_BitInt(255)) 3 >> s`. There are no aggregate structures; the regression focuses entirely on signed wide-integer shift semantics.

## Control Flow
If `__BITINT_MAXWIDTH__ >= 255`, `main` calls `foo(51)` and aborts unless the exact result is `-1`. Otherwise the test exits immediately.

## Dependencies
The source depends on C23 `_BitInt`, standard signed right-shift lowering, and the DejaGnu runtime harness. It uses `-std=c23 -pedantic-errors` and the standard expensive-test skips.

## Integration Points
This test exercises front-end typing and middle-end simplification of signed wide shifts. It is most relevant to compiler code that canonicalizes sign-propagating shifts or folds constants.

## Risks
If the compiler accidentally treats the shift as logical, truncates the value incorrectly, or folds the sign bit using the wrong width, the result becomes non-`-1` and the runtime abort catches it.

## Test/Build Signals
Success signal: runtime completion with no abort. Build signal: the width guard prevents the check on targets that do not support 255-bit integers.
