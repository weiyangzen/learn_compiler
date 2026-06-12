# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-77.c

## Purpose
This PR `tree-optimization/119722` test checks a rotate-left on a tiny `_BitInt(13)` value that is then widened and combined with a shifted slice of a 33300-bit global. With all globals zero-initialized and rotation count zero, the final `unsigned` result must be `8`.

## Important APIs/Data Structures
Global `unsigned _BitInt(33300) g` defaults to zero. `foo(long c)` computes `b = __builtin_stdc_rotate_left((unsigned _BitInt(13)) 8, c)` and returns `((unsigned _BitInt(50))(g >> 50) + ({ unsigned _BitInt(300) unused; b; }))`.

## Control Flow
`main` calls `foo(0)` and aborts unless the return value is `8`.

## Dependencies
The source depends on very wide `_BitInt`, statement expressions, the rotate builtin, and the explicit optimization flags `-O2 -fno-tree-forwprop -fno-tree-copy-prop -fno-tree-fre`.

## Integration Points
This is a middle-end regression designed to stress value propagation and expression folding in the presence of bizarre width changes and a statement expression.

## Risks
The main risks are mishandling the rotate-zero case, dropping the widened temporary, or incorrectly folding the statement expression’s value. Any of those breaks the final `8`.

## Test/Build Signals
Success signal: `foo(0)` returns `8`. Build signal: the width requirement is extremely high at 33300 bits.
