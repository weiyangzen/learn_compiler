# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-9.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `stpcpy` end-pointer propagation, elimination or preservation of `strchr(..., 0)`, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies. Source comments document expected transform boundaries such as String length for p varies, therefore strchr below isn't optimized away.; String length is constant for both alternatives, and strlen is optimized away..

## Important APIs/Data Structures
Defined functions: `fn1`, `fn2`, `fn3`, `fn4`, `main`. Important storage shapes are fixed-size character arrays; the file declares 3 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `strchr`, `memset`, `memcmp`, `abort`.

## Control Flow
Helper routines `fn1, fn2, fn3, fn4` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include bounded `for` loops over evolving string state, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fno-code-hoisting -fdump-tree-strlen -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized`, `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as String length for p varies, therefore strchr below isn't optimized away.; String length is constant for both alternatives, and strlen is optimized away..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fno-code-hoisting -fdump-tree-strlen -fdump-tree-optimized`. Verification directives: expects `strlen \\(` 5 time(s) in `strlen1`; expects `memcpy \\(` 6 time(s) in `strlen1`; expects `strcpy \\(` 1 time(s) in `strlen1`; expects `strcat \\(` 0 time(s) in `strlen1`; plus 3 more dump assertion(s).
