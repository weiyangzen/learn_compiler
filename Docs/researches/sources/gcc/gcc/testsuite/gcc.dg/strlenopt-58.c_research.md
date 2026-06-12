# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-58.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_wide`. Primary APIs and builtins: `strlen`, `memchr`. Relevant macros: `CONCAT`, `CAT`, `FAILNAME`, `FAIL`, `ELIM`, `T`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_wide` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O1 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O1 -Wall -fdump-tree-optimized`. Target/build qualifiers: `static const wchar_t wsx[] = L"\x12345678";		/* { dg-warning "hex escape" "" { target { ! 4byte_wchar_t } } } */`; `static const wchar_t ws4[] = L"\x00123456\x12005678\x12340078\x12345600";		/* { dg-warning "hex escape" "" { target { ! 4byte_wchar_t } } } */`; `ELIM (memchr (L"\x12345678", 0, sizeof (wchar_t)) == 0);		/* { dg-warning "hex escape" "" { target { ! 4byte_wchar_t } } } */`. Verification directives: expects `memchr` 0 time(s) in `optimized`; expects `call_in_true_branch_not_eliminated` 0 time(s) in `optimized`.
