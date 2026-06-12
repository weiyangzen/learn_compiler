# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pragma_arch_switch_2.c

## Purpose
This `assemble`-mode GCC ARM testsuite file is anchored by the source comment "Test for switching architectures during compilation." and targets `pragma_arch_switch_2.c`. It verifies that `#pragma GCC target` and target attributes correctly switch ARM feature state, predefined macros, or emitted assembler directives.

## Important APIs/Data Structures
- Primary file-local entry points are `test_assembly`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important called operations include `__volatile__`; these are usually ARM intrinsics, helper routines, or builtins that force a particular backend path.
- Pragmas such as `#pragma GCC target ("arch=armv6+fp")` are part of the effective API because they mutate the active ARM target state inside the translation unit.

## Control Flow
- For pragma-driven cases, the main flow is compile-time: the file pushes or sets target options, emits code under that state, then pops or resets the options to check restoration.

## Dependencies
- Target gating and build options come from directives like `/* { dg-skip-if "instruction not valid on thumb" { *-*-* } { "-mthumb" } { "" } } */`, `/* { dg-require-effective-target arm_arm_ok } */`, `/* { dg-require-effective-target arm_arch_v5te_arm_ok } */`, `/* { dg-additional-options "-Wall -O2 -std=gnu99" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do assemble`.
- Build and gating signals are declared in `/* { dg-skip-if "instruction not valid on thumb" { *-*-* } { "-mthumb" } { "" } } */`, `/* { dg-require-effective-target arm_arm_ok } */`, `/* { dg-require-effective-target arm_arch_v5te_arm_ok } */`, `/* { dg-additional-options "-Wall -O2 -std=gnu99" } */`.
