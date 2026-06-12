# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pure-code/no-literal-pool.c

## Purpose
This `compile`-mode GCC ARM testsuite file exercises a narrow backend behavior for `no-literal-pool.c`. It checks `-mpure-code` constraints such as literal-pool avoidance, section flags, or constant materialization strategy. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `testsfp16`, `testsf`, `testdf`, `testll`, `testchar`, `foo`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important data shapes include `__fp16`, which are the vector or ABI-sensitive types steering instruction selection.
- DejaGnu directives like `/* { dg-final { scan-assembler-not "\\.(float|l\\?double|\d?byte|short|int|long|quad|word)\\s+\[^.\]" } } */`, `/* { dg-final { scan-assembler "text,\"0x20000006\"" } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- Loops are fixed-trip or data-parallel, intentionally written so the optimizer can fold them into a target instruction pattern rather than preserve scalar iteration.

## Dependencies
- Target gating and build options come from directives like `/* { dg-options "-mpure-code -mfp16-format=ieee" } */`, `/* { dg-skip-if "" { *-*-* } { "-g" "-fpic" "-fPIC" } { "" } } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.
- Pure-code coverage depends on `-mpure-code` and the target’s immediate-encoding capabilities, since those constraints determine whether constants can stay in code without literal pools.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.
- Pure-code scans are vulnerable to legitimate constant-materialization improvements that still satisfy the architectural intent but no longer match the historical regex.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-options "-mpure-code -mfp16-format=ieee" } */`, `/* { dg-skip-if "" { *-*-* } { "-g" "-fpic" "-fPIC" } { "" } } */`.
- Final success conditions include `/* { dg-final { scan-assembler-not "\\.(float|l\\?double|\d?byte|short|int|long|quad|word)\\s+\[^.\]" } } */`, `/* { dg-final { scan-assembler "text,\"0x20000006\"" } } */`.
