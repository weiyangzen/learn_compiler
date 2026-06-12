# Research: sources/gcc/gcc/testsuite/gcc.target/i386/headmerge-2.c

## Purpose
This compile-only optimization test checks that GCC head-merges repeated constant arguments across multiple outgoing calls, reducing duplicate materialization of the same immediate.

## Important APIs/data structures
Locally defined routines: `t`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `foo1, foo2, foo3, foo4, foo5, foo6`. The DejaGnu harness also depends on target gating: `/* { dg-require-effective-target nonpic } */`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `\\\$120|, 120`. Compiler-option integration is explicit through `-O2`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2`. Target gating: `/* { dg-require-effective-target nonpic } */`. Final checks: `/* { dg-final { scan-assembler-times "\\\$120|, 120" 1 } } */`.
