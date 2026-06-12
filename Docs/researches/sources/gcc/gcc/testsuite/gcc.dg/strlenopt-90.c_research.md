# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-90.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses rewriting `strcpy` into constant or bounded copies. Source comments document expected transform boundaries such as The final nul store must be retained but the second strlen call should be eliminated because the final length of the destination after the nul store must be equal to the index of the store.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
The file is mostly declarative and does not introduce a substantial new function body set. Primary APIs and builtins: `strlen`, `strcpy`, `abort`. Relevant macros: `NOIPA`, `T`.

## Control Flow
The file is declarative and exists to alter preprocessing or dump expectations rather than to add a new control-flow body. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as The final nul store must be retained but the second strlen call should be eliminated because the final length of the destination after the nul store must be equal to the index of the store..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-strlen`. Verification directives: expects `strlen \\(s_` 9 time(s) in `strlen1`; expects `strlen \\(\\&a` to be absent from `strlen1`; expects `a4\\\] = 0;` 2 time(s) in `strlen1`; expects `a4 \\\+ 1B\\\] = 0;` 1 time(s) in `strlen1`; plus 6 more dump assertion(s).
