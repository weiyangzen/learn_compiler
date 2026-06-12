# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-65.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_strcmp_elim`, `test_strncmp_elim`, `test_strcmp_keep`, `test_strncmp_keep`. Important storage shapes are fixed-size character arrays; the file declares 12 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strcpy`, `memcpy`, `strcmp`, `strncmp`. Relevant macros: `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ELIM_IF_TRUE`, `TEST_KEEP`, `FOLD`, `KEEP`, `CMPFUNC`, `CMPFUNC`, `CMPFUNC`, `CMPFUNC`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_strcmp_elim, test_strncmp_elim, test_strcmp_keep, test_strncmp_keep` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -Wno-string-compare -fdump-tree-optimized -ftrack-macro-expansion=0`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -Wno-string-compare -fdump-tree-optimized -ftrack-macro-expansion=0`. Verification directives: expects `call_in_true_branch_not_eliminated_` 0 time(s) in `optimized`; expects `call_made_in_true_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 11 time(s) in `optimized`; expects `call_made_in_false_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 11 time(s) in `optimized`.
