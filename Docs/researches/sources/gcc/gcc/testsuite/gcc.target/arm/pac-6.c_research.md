# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pac-6.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Check that GCC does .save and .cfi_offset directives with RA_AUTH_CODE pseudo hard-register." and targets `pac-6.c`. It validates pointer-authentication and branch-protection code generation by compiling or running a minimal function shape and checking the resulting prologue/epilogue sequences. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `bar`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important called operations include `foo`; these are usually ARM intrinsics, helper routines, or builtins that force a particular backend path.
- DejaGnu directives like `/* { dg-final { scan-assembler "\tpac\tip, lr, sp" } } */`, `/* { dg-final { scan-assembler "\taut\tip, lr, sp" } } */`, `/* { dg-final { scan-assembler-not "\tbti" } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- The file is mostly straight-line scaffolding across `bar`; each function exists to expose one backend decision point with minimal noise.

## Dependencies
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_arch_v8_1m_main_ok } */`, `/* { dg-require-effective-target mbranch_protection_ok } */`, `/* { dg-options "-mbranch-protection=pac-ret+leaf --save-temps -O0 -g" } */`, `/* { dg-add-options arm_arch_v8_1m_main } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.
- PAC coverage depends on architectures and toolchain components that accept authenticated return instructions and the selected `-mbranch-protection` mode.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.
- PAC expectations can age badly if the ABI or preferred prologue/epilogue sequence evolves, because these tests often assume exact authenticated-return shapes.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_arch_v8_1m_main_ok } */`, `/* { dg-require-effective-target mbranch_protection_ok } */`, `/* { dg-options "-mbranch-protection=pac-ret+leaf --save-temps -O0 -g" } */`, `/* { dg-add-options arm_arch_v8_1m_main } */`.
- Final success conditions include `/* { dg-final { scan-assembler "\tpac\tip, lr, sp" } } */`, `/* { dg-final { scan-assembler "\taut\tip, lr, sp" } } */`, `/* { dg-final { scan-assembler-not "\tbti" } } */`.
