# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-14gf.c

## Purpose
Acts as a wrapper around `strlenopt-14g.c`. It reruns that base scenario under `FORTIFY_SOURCE` so the same string-optimization test is validated against a different expansion path. Its distinguishing concern is Fortify lowering to checked builtins and the resulting dump counts.

## Important APIs/Data Structures
No new functions are defined here; executable code comes from the included implementation file `strlenopt-14g.c`. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `mempcpy`, `strchr`. Relevant macros: `FORTIFY_SOURCE`.

## Control Flow
Control flow is inherited from `strlenopt-14g.c`; this wrapper only adjusts macros, target requirements, and final dump expectations. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt-14g.c`. Additional dependencies: Fortify checked builtins via `strlenopt.h`, the `non_bionic` effective target, GNU/Linux or uClinux runtime support for target-gated tests, compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Wrapper-style inclusion means the same executable test body is reused under a different macro environment without duplicating the scenario logic. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
The main risk is wrapper drift: macro changes can alter builtin expansion or target gating while the included base scenario stays the same. The embedded comments highlight sensitive boundaries such as Compared to strlenopt-14gf.c, strcpy_chk with string literal as second argument isn't being optimized by builtins.c into memcpy..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fdump-tree-strlen`. Target/build qualifiers: `/* { dg-do run { target *-*-linux* *-*-gnu* *-*-uclinux* } } */`; `/* { dg-require-effective-target non_bionic } */`. Verification directives: expects `strlen \\(` 4 time(s) in `strlen1`; expects `__memcpy_chk \\(` 0 time(s) in `strlen1`; expects `__mempcpy_chk \\(` 0 time(s) in `strlen1`; expects `__strcpy_chk \\(` 0 time(s) in `strlen1`; plus 8 more dump assertion(s).
