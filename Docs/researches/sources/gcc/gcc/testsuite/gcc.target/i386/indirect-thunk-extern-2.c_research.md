# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-extern-2.c

## Purpose
This compile-only x86 retpoline or thunk test checks one variant of indirect-branch hardening under `-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk-extern, -fno-pic`. It focuses on how GCC chooses inline thunks, external thunks, CS-prefixed thunks, or attribute-driven overrides for the control transfer in `indirect-thunk-extern-2.c`.

## Important APIs/data structures
Locally defined routines: `male_indirect_jump`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
The file has no meaningful library dependency beyond the compiler, the DejaGnu harness, and the x86 backend options encoded in its directives.

## Integration points
The test is integrated directly with GCC’s x86 hardening options, so its output is consumed by the backend or regression harness rather than by a runtime library. The backend-facing contract is visible in the final scan clauses, which look for `mov(?:l|q)\[ \t\]*dispatch, jmp\[ \t\]*_?__x86_indirect_thunk_(r|e)ax`. Compiler-option integration is explicit through `-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk-extern, -fno-pic`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk-extern, -fno-pic`. Final checks: `/* { dg-final { scan-assembler "mov(?:l|q)\[ \t\]*dispatch" { target *-*-linux* } } } */, /* { dg-final { scan-assembler {leaq[ \t]*_dispatch} { target { lp64 && *-*-darwin* } } } } */, /* { dg-final { scan-assembler {movl[ \t]*_dispatch-L[0-9]+\$pb} { target { ia32 && *-*-darwin* } } } } */, /* { dg-final { scan-assembler "jmp\[ \t\]*_?__x86_indirect_thunk_(r|e)ax" } } */, /* { dg-final { scan-assembler-not {\t(lfence|pause)} } } */, /* { dg-final { scan-assembler-not {jmp[ \t]*\.?LIND} } } */, and 1 more`.
