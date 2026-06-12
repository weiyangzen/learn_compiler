# Research: sources/gcc/gcc/testsuite/gcc.target/i386/indirect-thunk-7.c

## Purpose
This compile-only x86 retpoline or thunk test checks one variant of indirect-branch hardening under `-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk -fjump-tables, -fno-pic`. It focuses on how GCC chooses inline thunks, external thunks, CS-prefixed thunks, or attribute-driven overrides for the control transfer in `indirect-thunk-7.c`.

## Important APIs/data structures
Locally defined routines: `bar`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `func0, func1, func2, func3, func4, func5`.

## Integration points
The test is integrated directly with GCC’s x86 hardening options, so its output is consumed by the backend or regression harness rather than by a runtime library. The backend-facing contract is visible in the final scan clauses, which look for `mov(?:l|q)\[ \t\]*\.L\[0-9\]+\\(,%, jmp\[ \t\]*_?__x86_indirect_thunk_(r|e)ax`. Compiler-option integration is explicit through `-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk -fjump-tables, -fno-pic`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mno-indirect-branch-register -mfunction-return=keep -mindirect-branch=thunk -fjump-tables, -fno-pic`. Final checks: `/* { dg-final { scan-assembler "mov(?:l|q)\[ \t\]*\.L\[0-9\]+\\(,%" { target *-*-linux* } } } */, /* { dg-final { scan-assembler {leaq[ \t]*L[0-9]+\(%rip\)} { target { lp64 && *-*-darwin* } } } } */, /* { dg-final { scan-assembler {addl[ \t]*L[0-9]+-L[0-9]+\$pb} { target { ia32 && *-*-darwin* } } } } */, /* { dg-final { scan-assembler "jmp\[ \t\]*_?__x86_indirect_thunk_(r|e)ax" } } */, /* { dg-final { scan-assembler {jmp[ \t]*\.?LIND} } } */, /* { dg-final { scan-assembler {call[ \t]*\.?LIND} } } */, and 2 more`.
