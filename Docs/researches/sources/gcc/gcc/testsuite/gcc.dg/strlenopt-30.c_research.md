# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-30.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `__builtin_strstr` prefix comparisons. Source comments document expected transform boundaries such as Do not perform transform, since strlen (t) is unknown.; Do not perform transform in this case, since t1 doesn't have single use.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`. Primary APIs and builtins: `__builtin_strncmp`, `__builtin_strstr`, `strlen`.

## Control Flow
The translation unit is organized as helper-style test functions such as `f1, f2, f3, f4, f5, f6, f7` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as Do not perform transform, since strlen (t) is unknown.; Do not perform transform in this case, since t1 doesn't have single use..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-strlen`. Verification directives: expects `__builtin_strncmp` 5 time(s) in `strlen1`.
