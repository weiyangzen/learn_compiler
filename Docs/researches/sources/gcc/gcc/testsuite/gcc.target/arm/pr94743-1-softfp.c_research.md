# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pr94743-1-softfp.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "PR target/94743" and targets `pr94743-1-softfp.c`. It serves as a reduced regression test for GCC bug `pr94743` on ARM.

## Important APIs/Data Structures
- Primary file-local entry points are `IRQ_HDLR_Test`, `IRQ_HDLR_Test2`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important called operations include `interrupt`, `a`; these are usually ARM intrinsics, helper routines, or builtins that force a particular backend path.
- Important data shapes include `dummy_t`, which are the vector or ABI-sensitive types steering instruction selection.
- Target-sensitive attributes such as `interrupt("IRQ"` are themselves under test because they change code-generation rules, emitted directives, or diagnostics.
- Diagnostic directives `{ /* { dg-warning { FP registers might be clobbered despite 'interrupt' attribute: compile with '-mgeneral-regs-only'} "" { target *-*-* } . } */`, `{ /* { dg-warning { FP registers might be clobbered despite 'interrupt' attribute: compile with '-mgeneral-regs-only'} "" { target *-*-* } . } */` are substantive because the expected warning or error is the behavior being validated.

## Control Flow
- Interrupt handlers are intentionally tiny; the point is to force ARM-specific prologue/epilogue or warning logic, not to exercise complex runtime behavior.

## Dependencies
- Target gating and build options come from directives like `/* { dg-skip-if "do not override -mfloat-abi" { *-*-* } { "-mfloat-abi=*" } {"-mfloat-abi=softfp" } } */`, `/* { dg-require-effective-target arm_vfp_ok } */`, `/* { dg-add-options arm_vfp } */`, `/* { dg-additional-options "-mfloat-abi=softfp" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Diagnostic cases integrate with GCC warning/error plumbing by asserting that the front end and ARM backend surface the expected message at compile time.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-skip-if "do not override -mfloat-abi" { *-*-* } { "-mfloat-abi=*" } {"-mfloat-abi=softfp" } } */`, `/* { dg-require-effective-target arm_vfp_ok } */`, `/* { dg-add-options arm_vfp } */`, `/* { dg-additional-options "-mfloat-abi=softfp" } */`.
- Expected diagnostics are declared with `{ /* { dg-warning { FP registers might be clobbered despite 'interrupt' attribute: compile with '-mgeneral-regs-only'} "" { target *-*-* } . } */`, `{ /* { dg-warning { FP registers might be clobbered despite 'interrupt' attribute: compile with '-mgeneral-regs-only'} "" { target *-*-* } . } */`.
