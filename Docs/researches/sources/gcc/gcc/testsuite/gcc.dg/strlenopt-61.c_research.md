# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-61.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_a4_4`, `test_a3_4_5`, `test_sa4`, `test_ta2`. Named data structures: `struct S`, `struct T`. Primary APIs and builtins: `strlen`. Relevant macros: `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `A`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_a4_4, test_a3_4_5, test_sa4, test_ta2` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-Wall -fdump-tree-gimple -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized`, `strlen1` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-Wall -fdump-tree-gimple -fdump-tree-optimized`. Verification directives: expects `failure` to be absent from `optimized`; expects `strlen1` to be absent from `gimple`.
