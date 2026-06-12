# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/acle_sqrt.c

## Purpose
This file checks that ACLE math builtins map directly to the expected AArch64 floating-point instructions. It is a code-generation lock for intrinsic lowering rather than a numerical library test.

## Important APIs/Data Structures
Named functions visible in the file include test_acle_sqrt, test_acle_sqrtf. The relevant public header surface is arm_acle.h.

## Control Flow
Each helper is a single intrinsic wrapper, so control flow is linear. That sparseness is deliberate: any extra logic would obscure whether the backend really selected `fmadd`/`fsqrt` for the builtin.

## Dependencies
Local dependencies from the listed set are arm_acle.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do compile , dg-options "-O2" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-O2" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
