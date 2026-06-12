# Research: sources/gcc/gcc/testsuite/gcc.target/arm/sibcall-1.c

## Purpose
This `compile`-mode GCC ARM testsuite file exercises a narrow backend behavior for `sibcall-1.c`. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `func2`, `func1`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important called operations include `tfunc2`; these are usually ARM intrinsics, helper routines, or builtins that force a particular backend path.
- Important data shapes include `arr16_t`, which are the vector or ABI-sensitive types steering instruction selection.
- Preprocessor generators `noinline` stamp out test families so one file can cover multiple widths, signedness variants, or operand forms.
- Target-sensitive attributes such as `noinline` are themselves under test because they change code-generation rules, emitted directives, or diagnostics.
- DejaGnu directives like `/* { dg-final { scan-assembler "\tb\tfunc2(\\(PLT\\))?\n" } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- Much of the behavior is replicated through macro expansion, so the meaningful control flow is the repeated loop or straight-line expression inside each generated function body.

## Dependencies
- Target gating and build options come from directives like `/* { dg-options "-O2" } */`, `/* { dg-skip-if "FDPIC does not support sibcall optimization" { arm*-*-uclinuxfdpiceabi } "*" "" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-options "-O2" } */`, `/* { dg-skip-if "FDPIC does not support sibcall optimization" { arm*-*-uclinuxfdpiceabi } "*" "" } */`.
- Final success conditions include `/* { dg-final { scan-assembler "\tb\tfunc2(\\(PLT\\))?\n" } } */`.
