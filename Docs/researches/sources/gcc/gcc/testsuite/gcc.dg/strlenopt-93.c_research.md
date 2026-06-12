# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-93.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses constant folding of builtin length queries. Source comments document expected transform boundaries such as The longest string stored in EAA is 15 characters.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `eaa_test`, `epa_test`, `spa_test`, `init`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_strlen`, `strlen`.

## Control Flow
The translation unit is organized as helper-style test functions such as `eaa_test, epa_test, spa_test, init` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as The longest string stored in EAA is 15 characters..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `eaa_ok` 1 time(s) in `optimized`; expects `eaa_fail` to be absent from `optimized`; expects `epa_ok` 1 time(s) in `optimized`; expects `spa_ok` 1 time(s) in `optimized`.
