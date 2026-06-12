# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-49.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `len1`, `len`, `lenx`, `leny`, `cmp88`. Important storage shapes are fixed-size character arrays; the file declares 7 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `memcmp`.

## Control Flow
The translation unit is organized as helper-style test functions such as `len1, len, lenx, leny, cmp88` and relies on optimizer dumps instead of a runtime driver. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O0 -Wall -fdump-tree-gimple`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O0 -Wall -fdump-tree-gimple`. Verification directives: expects `strlen1` 0 time(s) in `gimple`; expects `len0 = 0;` 1 time(s) in `gimple`; expects `len = 18;` 1 time(s) in `gimple`; expects `lenx = 8;` 1 time(s) in `gimple`; plus 2 more dump assertion(s).
