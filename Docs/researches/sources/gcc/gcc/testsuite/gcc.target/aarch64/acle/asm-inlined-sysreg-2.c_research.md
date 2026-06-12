# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/asm-inlined-sysreg-2.c

## Purpose
This file tests guarded inline-assembly access to system registers. Its purpose is to ensure GCC and the assembler either reject or accept named sysregs according to the enabled architectural features and the `-menable-sysreg-checking` mode.

## Important APIs/Data Structures
Named functions visible in the file include read_write_using_sysreg, main. Preprocessor hooks/macros used here include INPUT.

## Control Flow
A tiny inline helper emits `msr`/`mrs` to the named system register and `main` calls it once. The important distinction is whether guarding plus feature flags allow those asm operands to reach the assembler or intentionally reject them.

## Dependencies
Dependencies are intentionally narrow; most tests rely only on the compiler, the DejaGnu harness, and any explicitly included target headers.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-require-effective-target aarch64_sysreg_guarding_ok , dg-options "-save-temps -O2 -menable-sysreg-checking -march=armv8-a+gcs" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Notable build options: dg-options "-save-temps -O2 -menable-sysreg-checking -march=armv8-a+gcs" . Target gating: dg-require-effective-target aarch64_sysreg_guarding_ok . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
