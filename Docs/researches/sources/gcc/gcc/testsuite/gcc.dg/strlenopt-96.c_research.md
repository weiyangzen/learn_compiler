# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-96.c

## Purpose
Regression test for `PR tree-optimization/117057`. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `foo`, `bar`, `baz`, `qux`. Important storage shapes are fixed-size character arrays; the file declares 4 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`.

## Control Flow
The translation unit is organized as helper-style test functions such as `foo, bar, baz, qux` and relies on optimizer dumps instead of a runtime driver. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Vector-store cases add representation and endianness risk because length must be inferred from written bytes rather than explicit string literals.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Target/build qualifiers: `/* { dg-additional-options "-msse" { target { i?86-*-* x86_64-*-* } } } */`; `/* { dg-final { scan-tree-dump-times "return \[0-9\]*;" 4 "optimized" { target i?86-*-* x86_64-*-* aarch64*-*-* powerpc*-*-* } } } */`. Verification directives: expects `return \[0-9\]*;` 4 time(s) in `optimized`.
