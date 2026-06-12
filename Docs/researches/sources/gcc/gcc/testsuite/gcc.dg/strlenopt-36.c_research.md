# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-36.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. Source comments document expected transform boundaries such as The following two calls are folded too early which defeats the strlen() optimization. T (strlen (a2) == 1); T (strlen (a1) == 0);. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_array`. Important storage shapes are fixed-size character arrays; the file declares 3 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`. Relevant macros: `TEST_FAIL`, `T`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_array` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as The following two calls are folded too early which defeats the strlen() optimization. T (strlen (a2) == 1); T (strlen (a1) == 0);.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Verification directives: expects `failure_on_line` to be absent from `optimized`.
