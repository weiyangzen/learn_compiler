# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-attr-8.c

## Purpose
This compile-only x86 retpoline or thunk test checks one variant of indirect-branch hardening under `-O2 -mfunction-return=keep -mindirect-branch=thunk, -fno-pic`. It focuses on how GCC chooses inline thunks, external thunks, CS-prefixed thunks, or attribute-driven overrides for the control transfer in `indirect-thunk-attr-8.c`.

## Important APIs/data structures
Locally defined routines: `bar`. Attributes that steer backend behavior: `indirect_branch("keep")`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `func0, func1, func2, func3, func4, func5`.

## Integration points
The test is integrated directly with GCC’s x86 hardening options, so its output is consumed by the backend or regression harness rather than by a runtime library. The backend-facing contract is visible in the final scan clauses, which look for `_?__x86_indirect_thunk`. Compiler-option integration is explicit through `-O2 -mfunction-return=keep -mindirect-branch=thunk, -fno-pic`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mfunction-return=keep -mindirect-branch=thunk, -fno-pic`. Final checks: `/* { dg-final { scan-assembler-not "_?__x86_indirect_thunk" } } */, /* { dg-final { scan-assembler-not {\t(lfence|pause)} } } */, /* { dg-final { scan-assembler-not {jmp[ \t]*\.?LIND} } } */, /* { dg-final { scan-assembler-not {call[ \t]*\.?LIND} } } */`.
