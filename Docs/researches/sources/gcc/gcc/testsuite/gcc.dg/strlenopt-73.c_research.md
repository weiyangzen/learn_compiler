# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-73.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies. Source comments document expected transform boundaries such as The following tests assume GCC transforms the memcpy calls into long long assignments which it does only on targets that define the MOVE_MAX macro to 8 or higher. Enable on a set of targets known to do that.; The following tests assume GCC transforms the memcpy calls into int128_t assignments which it does only on targets that define the MOVE_MAX macro to 16. That's only s390 and x86_64 with int128_t support.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_copy_cond_equal_length`, `test_copy_cond_unequal_length_i64`, `test_copy_cond_unequal_length_i128`. Important storage shapes are fixed-size character arrays; the file declares 8 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `memcpy`. Relevant macros: `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ELIM`, `T`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_copy_cond_equal_length, test_copy_cond_unequal_length_i64, test_copy_cond_unequal_length_i128` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as The following tests assume GCC transforms the memcpy calls into long long assignments which it does only on targets that define the MOVE_MAX macro to 8 or higher. Enable on a set of targets known to do that.; The following tests assume GCC transforms the memcpy calls into int128_t assignments which it does only on targets that define the MOVE_MAX macro to 16. That's only s390 and x86_64 with int128_t support..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Target/build qualifiers: `{ dg-require-effective-target non_strict_align } */`. Verification directives: expects `strlen` 0 time(s) in `optimized`; expects `_not_eliminated_` 0 time(s) in `optimized`.
