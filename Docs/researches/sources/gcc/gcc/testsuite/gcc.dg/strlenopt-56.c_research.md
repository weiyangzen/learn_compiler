# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-56.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `A`, `test_lengths`, `test_contents`. Important storage shapes are fixed-size character arrays; the file declares 6 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_abort`, `strlen`, `strcmp`, `abort`. Relevant macros: `A`.

## Control Flow
The translation unit is organized as helper-style test functions such as `A, test_lengths, test_contents` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O -Wall -fexec-charset=IBM1047 -fdump-tree-gimple -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized`, `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O -Wall -fexec-charset=IBM1047 -fdump-tree-gimple -fdump-tree-optimized`. Verification directives: expects `strlen1` 0 time(s) in `gimple`; expects `strcmp` 0 time(s) in `gimple`; expects `abort` 0 time(s) in `optimized`.
