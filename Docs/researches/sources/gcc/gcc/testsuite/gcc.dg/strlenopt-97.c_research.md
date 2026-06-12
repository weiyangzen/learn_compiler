# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-97.c

## Purpose
Regression test for `PR tree-optimization/125079`. The scenario stresses `stpcpy` end-pointer propagation, rewriting `strcpy` into constant or bounded copies, rewriting concatenation chains, constant folding of builtin length queries. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `bar`, `baz`. Important storage shapes are fixed-size character arrays; the file declares 2 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin___strcpy_chk`, `__builtin___strcat_chk`, `__builtin___stpcpy_chk`, `__builtin_strlen`, `stpcpy`.

## Control Flow
The translation unit is organized as helper-style test functions such as `bar, baz` and relies on optimizer dumps instead of a runtime driver. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -fdump-tree-strlen1`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-strlen1`. Verification directives: expects `__builtin___strcpy_chk \\\(` 1 time(s) in `strlen1`; expects `__builtin___strcpy_chk \\\(\[^\n\r]*, 64\\\)` to be absent from `strlen1`; expects `__builtin___stpcpy_chk \\\(` 1 time(s) in `strlen1`; expects `__builtin___stpcpy_chk \\\(\[^\n\r]*, 128\\\)` to be absent from `strlen1`.
