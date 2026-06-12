# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-79.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern.

## Important APIs/Data Structures
Defined functions: `main`. Named data structures: `struct stringpool_t`. Primary APIs and builtins: `__builtin_abort`, `__builtin_printf`, `strlen`. Relevant macros: `assert`, `stringpool`.

## Control Flow
`main` performs the complete setup, operation, and assertion sequence directly. Visible control-flow features include conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
