# Research: sources/gcc/gcc/testsuite/gcc.target/i386/harden-sls-4.c

## Purpose
This compile-only security test checks Straight Line Speculation hardening on x86 for the exact branch style selected by `-O2 -mindirect-branch=keep -mharden-sls=all, -fno-pic`. It keeps control flow minimal so the final scan can focus on thunk selection and `int3` placement.

## Important APIs/data structures
Locally defined routines: `foo`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `fptr`.

## Integration points
The test is integrated directly with GCC’s x86 hardening options, so its output is consumed by the backend or regression harness rather than by a runtime library. The backend-facing contract is visible in the final scan clauses, which look for `jmp\[ \t\]+\\*_?fptr, movl\[ \t\]+fptr\\(%rip\\), %eax, jmp\[ \t\]+\\*%rax, int3`. Compiler-option integration is explicit through `-O2 -mindirect-branch=keep -mharden-sls=all, -fno-pic`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mindirect-branch=keep -mharden-sls=all, -fno-pic`. Final checks: `/* { dg-final { scan-assembler "jmp\[ \t\]+\\*_?fptr" { target { ! x32 } } } } */, /* { dg-final { scan-assembler "movl\[ \t\]+fptr\\(%rip\\), %eax" { target x32 } } } */, /* { dg-final { scan-assembler "jmp\[ \t\]+\\*%rax" { target x32 } } } */, /* { dg-final { scan-assembler-times "int3" 1 } } */`.
