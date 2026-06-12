# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pragma_cpp_fma.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Test that FMA macro is correctly undef." and targets `pragma_cpp_fma.c`. It verifies that `#pragma GCC target` and target attributes correctly switch ARM feature state, predefined macros, or emitted assembler directives.

## Important APIs/Data Structures
- Pragmas such as `#pragma GCC target ("fpu=vfp")`, `#pragma GCC push_options`, `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`, `#pragma GCC pop_options`, `#pragma GCC push_options` are part of the effective API because they mutate the active ARM target state inside the translation unit.

## Control Flow
- For pragma-driven cases, the main flow is compile-time: the file pushes or sets target options, emits code under that state, then pops or resets the options to check restoration.

## Dependencies
- Target gating and build options come from directives like `/* { dg-skip-if "Default no fma" { *-*-* } { "-mfpu=*vfpv4*" "-mfpu=*armv8"} } */`, `/* { dg-skip-if "-mpure-code supports M-profile without Neon only" { *-*-* } { "-mpure-code" } } */`, `/* { dg-require-effective-target arm_fp_ok } */`, `/* { dg-add-options arm_fp } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-skip-if "Default no fma" { *-*-* } { "-mfpu=*vfpv4*" "-mfpu=*armv8"} } */`, `/* { dg-skip-if "-mpure-code supports M-profile without Neon only" { *-*-* } { "-mpure-code" } } */`, `/* { dg-require-effective-target arm_fp_ok } */`, `/* { dg-add-options arm_fp } */`.
