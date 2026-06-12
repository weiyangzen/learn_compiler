# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-4.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `stpcpy` end-pointer propagation, elimination or preservation of `strchr(..., 0)`, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies. Source comments document expected transform boundaries such as If stpcpy can't be used, this is optimized into strcpy (p, q); strcat (p, r); memcpy (p + strlen (p), "abcd", 5); If stpcpy can be used (see strlenopt-4g.c test), this is optimized into memcpy (stpcpy (stpcpy (p, q), r), "abcd", 5);; If stpcpy can't be used, this is optimized into memcpy (p, "abcd", 4); strcpy (p + 4, q); strcat (p, r); If stpcpy can be used, this is optimized into memcpy (p, "abcd", 4); strcpy (stpcpy (p + 4, q), r);.

## Important APIs/Data Structures
Defined functions: `foo`, `bar`, `baz`, `main`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `strchr`, `memset`, `memcmp`, `abort`.

## Control Flow
Helper routines `foo, bar, baz` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as If stpcpy can't be used, this is optimized into strcpy (p, q); strcat (p, r); memcpy (p + strlen (p), "abcd", 5); If stpcpy can be used (see strlenopt-4g.c test), this is optimized into memcpy (stpcpy (stpcpy (p, q), r), "abcd", 5);; If stpcpy can't be used, this is optimized into memcpy (p, "abcd", 4); strcpy (p + 4, q); strcat (p, r); If stpcpy can be used, this is optimized into memcpy (p, "abcd", 4); strcpy (stpcpy (p + 4, q), r);.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fdump-tree-strlen`. Verification directives: expects `strlen \\(` 3 time(s) in `strlen1`; expects `memcpy \\(` 4 time(s) in `strlen1`; expects `strcpy \\(` 3 time(s) in `strlen1`; expects `strcat \\(` 3 time(s) in `strlen1`; plus 2 more dump assertion(s).
