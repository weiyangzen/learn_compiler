# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/fp8.c

## Purpose
This file tests direct use of the `fpmr` system register through ACLE-compatible inline-asm constraints. It is mainly a register allocation and instruction-emission check for the new FP8 control register.

## Important APIs/Data Structures
Named functions visible in the file include test_write_fpmr_sysreg_asm_64, test_write_fpmr_sysreg_asm_32, test_write_fpmr_sysreg_asm_16, test_write_fpmr_sysreg_asm_8, test_zero_fpmr_sysreg_asm_64, test_zero_fpmr_sysreg_asm_32, and 6 more. The relevant public header surface is arm_acle.h.

## Control Flow
Each function is a single inline-asm register-transfer pattern using the `fpmr` register name and `Umv` constraint. The interesting flow is allocator/codegen flow: read paths must become `mrs`, write paths must become `msr`, and zero constants should ideally use `xzr`.

## Dependencies
Compiler-provided or system headers referenced directly are arm_acle.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do compile , dg-options "-O1 -march=armv8-a -moverride=tune=cheap_fpmr_write" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-O1 -march=armv8-a -moverride=tune=cheap_fpmr_write" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
