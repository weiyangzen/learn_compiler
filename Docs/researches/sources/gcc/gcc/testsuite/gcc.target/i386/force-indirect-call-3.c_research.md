# Research: sources/gcc/gcc/testsuite/gcc.target/i386/force-indirect-call-3.c

## Purpose
This compile-only test checks how `-mforce-indirect-call` rewrites call sites under `-O2 -mforce-indirect-call -mcmodel=medium`. The body is intentionally tiny so the final assembler scan can count whether GCC emitted indirect `call`/`jmp` sequences instead of direct edges.

## Important APIs/data structures
Included support comes from `"force-indirect-call-1.c"`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Source-level dependencies: `"force-indirect-call-1.c"`. The DejaGnu harness also depends on target gating: `/* { dg-require-effective-target lp64 } */`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `(?:call|jmp)\[ \\t\]+\\*%`. Compiler-option integration is explicit through `-O2 -mforce-indirect-call -mcmodel=medium`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mforce-indirect-call -mcmodel=medium`. Target gating: `/* { dg-require-effective-target lp64 } */`. Final checks: `/* { dg-final { scan-assembler-times "(?:call|jmp)\[ \\t\]+\\*%" 3 } } */`.
