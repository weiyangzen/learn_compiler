# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-86.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses zero-initialized storage reasoning, stack-allocation object-size reasoning, constant folding of builtin length queries. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `keep_strlen_calloc_store_cst_memset`, `keep_strlen_calloc_store_var_memset`, `keep_strlen_calloc_store_memset_2`. Primary APIs and builtins: `__builtin_strlen`, `strlen`, `calloc`.

## Control Flow
The translation unit is organized as helper-style test functions such as `keep_strlen_calloc_store_cst_memset, keep_strlen_calloc_store_var_memset, keep_strlen_calloc_store_memset_2` and relies on optimizer dumps instead of a runtime driver. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Allocation-sensitive cases also stress object-size and alias reasoning around fresh storage.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Verification directives: expects `__builtin_strlen` 4 time(s) in `optimized`.
