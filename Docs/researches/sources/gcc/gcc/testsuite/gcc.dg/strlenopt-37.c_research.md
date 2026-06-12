# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-37.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `T`, `test_memarray_eq`, `test_memarray_gt`. Named data structures: `struct MemArray7`, `struct MemArray6`, `struct MemArray5`, `struct MemArray4`, `struct MemArray3`, `struct MemArray2`, `struct MemArray1`, `struct MemArray0`, `struct MemArrayX`, `struct MemArrays`. Primary APIs and builtins: `strlen`. Relevant macros: `T`.

## Control Flow
The translation unit is organized as helper-style test functions such as `T, test_memarray_eq, test_memarray_gt` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Verification directives: expects `if_stmt_on_line` 27 time(s) in `optimized`; expects `else_stmt_on_line` 27 time(s) in `optimized`.
