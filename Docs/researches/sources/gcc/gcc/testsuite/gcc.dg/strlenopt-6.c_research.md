# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-6.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, `stpcpy` end-pointer propagation, elimination or preservation of `strchr(..., 0)`, copy-size propagation through `memcpy`. Source comments document expected transform boundaries such as Once PTA is fixed, we'll need just one strlen here, without the memcpy.; This is here just because PTA can't figure that *q = '\0' store below can't change p's length. In this case we have one strlen and one memcpy here..

## Important APIs/Data Structures
Defined functions: `foo`, `bar`, `main`. Important storage shapes are fixed-size character arrays; the file declares 2 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `strchr`, `strcmp`, `memset`, `malloc`, `free`, `abort`.

## Control Flow
Helper routines `foo, bar` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information. Allocation-sensitive cases also stress object-size and alias reasoning around fresh storage. The embedded comments highlight sensitive boundaries such as Once PTA is fixed, we'll need just one strlen here, without the memcpy.; This is here just because PTA can't figure that *q = '\0' store below can't change p's length. In this case we have one strlen and one memcpy here..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fdump-tree-strlen`. Verification directives: expects `strlen \\(` 2 time(s) in `strlen1`; expects `memcpy \\(` 7 time(s) in `strlen1`; expects `strcpy \\(` 0 time(s) in `strlen1`; expects `strcat \\(` 0 time(s) in `strlen1`; plus 2 more dump assertion(s).
