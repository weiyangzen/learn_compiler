# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-39.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses rewriting `strcpy` into constant or bounded copies. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `copy_from_global_str`, `copy_from_local_str`, `copy_from_local_memstr`, `copy_to_local_str`, `copy_to_local_memstr`. Important storage shapes are fixed-size character arrays; the file declares 6 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `abort`. Relevant macros: `STR`.

## Control Flow
The translation unit is organized as helper-style test functions such as `copy_from_global_str, copy_from_local_str, copy_from_local_memstr, copy_to_local_str, copy_to_local_memstr` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Target/build qualifiers: `{ dg-do compile { target i?86-*-* x86_64-*-* } }`. Verification directives: expects `(abort|strlen) \\(\\)` to be absent from `optimized`.
