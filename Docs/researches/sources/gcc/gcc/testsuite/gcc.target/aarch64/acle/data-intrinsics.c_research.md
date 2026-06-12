# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/data-intrinsics.c

## Purpose
This file is a broad code-generation test for ACLE data-processing intrinsics such as count-leading-zeros, bit reverse, byte reverse, and rotates. It exists to pin each intrinsic to the intended AArch64 instruction form.

## Important APIs/Data Structures
Named functions visible in the file include test_clz, test_clzl, test_clzll, test_cls, test_clsl, test_clsll, and 32 more. The relevant public header surface is arm_acle.h.

## Control Flow
The file is a catalog of one-function wrappers, followed by a few memory-using variants to stop the optimizer from collapsing everything to constants. This gives the body-matcher both register-only and load/store contexts for the same intrinsic family.

## Dependencies
Local dependencies from the listed set are arm_acle.h.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do assemble , dg-additional-options "--save-temps -O1" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do assemble . Notable build options: dg-additional-options "--save-temps -O1" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
