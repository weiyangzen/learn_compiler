# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-extern-5.c

## Purpose
This compile-only x86 retpoline or thunk test checks one variant of indirect-branch hardening under `-O2 -mno-indirect-branch-register -mfunction-return=keep -fpic -fno-plt -mindirect-branch=thunk-extern`. It focuses on how GCC chooses inline thunks, external thunks, CS-prefixed thunks, or attribute-driven overrides for the control transfer in `indirect-thunk-extern-5.c`.

## Important APIs/data structures
Locally defined routines: `foo`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `bar`.

## Integration points
The test is integrated directly with GCC’s x86 hardening options, so its output is consumed by the backend or regression harness rather than by a runtime library. The backend-facing contract is visible in the final scan clauses, which look for `mov(?:l|q)\[ \t\]*bar@GOT, jmp\[ \t\]*__x86_indirect_thunk_(r|e)ax, jmp\[ \t\]*\.LIND, call\[ \t\]*\.LIND`. Compiler-option integration is explicit through `-O2 -mno-indirect-branch-register -mfunction-return=keep -fpic -fno-plt -mindirect-branch=thunk-extern`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mno-indirect-branch-register -mfunction-return=keep -fpic -fno-plt -mindirect-branch=thunk-extern`. Final checks: `/* { dg-final { scan-assembler "mov(?:l|q)\[ \t\]*bar@GOT" } } */, /* { dg-final { scan-assembler "jmp\[ \t\]*__x86_indirect_thunk_(r|e)ax" } } */, /* { dg-final { scan-assembler-not {\t(lfence|pause)} } } */, /* { dg-final { scan-assembler-not "jmp\[ \t\]*\.LIND" } } */, /* { dg-final { scan-assembler-not "call\[ \t\]*\.LIND" } } */`.
