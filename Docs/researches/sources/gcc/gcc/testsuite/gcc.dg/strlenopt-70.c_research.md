# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-70.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies, rewriting concatenation chains. Source comments document expected transform boundaries such as Verify that 'strlen (A) EXPECT' is folded to true. When non-null, the first sizeof (INIT) - 1 bytes of the INIT arrray are stored in A first, followed by *(TYPE*)A = ASSIGN.; Same as T but works around the optimizer dropping the initializing store before the assignment and defeating the strlen optimization.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `ELT`, `store_16bit_le`, `store_32bit`, `store_64bit`, `store_128bit`. Important storage shapes are fixed-size character arrays; the file declares 2 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `memcpy`. Relevant macros: `CHAR_BIT`, `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ELIM`, `T`, `TX`, `ELT`.

## Control Flow
The translation unit is organized as helper-style test functions such as `ELT, store_16bit_le, store_32bit, store_64bit, store_128bit` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as Verify that 'strlen (A) EXPECT' is folded to true. When non-null, the first sizeof (INIT) - 1 bytes of the INIT arrray are stored in A first, followed by *(TYPE*)A = ASSIGN.; Same as T but works around the optimizer dropping the initializing store before the assignment and defeating the strlen optimization..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Verification directives: expects `strlen` 0 time(s) in `optimized`; expects `_not_eliminated_` 0 time(s) in `optimized`.
