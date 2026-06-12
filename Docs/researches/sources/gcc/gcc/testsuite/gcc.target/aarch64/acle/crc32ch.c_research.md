# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/crc32ch.c

## Purpose
This file validates one CRC32 ACLE intrinsic and its direct lowering to the matching architectural instruction. Each file isolates one width/signedness variant so the backend pattern is easy to attribute.

## Important APIs/Data Structures
Named functions visible in the file include test_crc32ch. The relevant public header surface is arm_acle.h.

## Control Flow
Control flow is one return statement per file. The wrapper isolates the targeted intrinsic so assembler matching can prove the exact mnemonic without unrelated code motion.

## Dependencies
Local dependencies from the listed set are arm_acle.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do assemble , dg-options "-save-temps -O2 -march=armv8-a+crc" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do assemble . Notable build options: dg-options "-save-temps -O2 -march=armv8-a+crc" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
