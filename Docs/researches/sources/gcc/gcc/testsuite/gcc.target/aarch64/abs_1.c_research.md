# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/abs_1.c

## Purpose
This file is an AArch64 absolute-value regression/codegen test. It verifies either scalar `abs` lowering, vector `vabs` behavior, or related pattern-selection details such as avoiding an unintended `sabd` transform.

## Important APIs/Data Structures
Named functions visible in the file include abs64, abs64_in_dreg, main. Key APIs include `llabs`, NEON `vabs_s16`/`vsub_s16` helpers, `__builtin_fabsf`, and direct assembler scans for the preferred lowering.

## Control Flow
The run-time path computes absolute values on carefully chosen inputs and aborts on mismatch, while `dg-final` assembler scans check the desired instruction-form side effect. That combination catches both semantic breakage and code-shape regressions.

## Dependencies
Dependencies are intentionally narrow; most tests rely only on the compiler, the DejaGnu harness, and any explicitly included target headers.

## Integration Points
These tests integrate with the standard GCC target testsuite flow: compile or run under AArch64-specific options, then inspect either program behavior or emitted assembly. Observed harness directives include dg-do run , dg-options "-O2 -fno-inline --save-temps" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do run . Notable build options: dg-options "-O2 -fno-inline --save-temps" . Assembler shape is part of the acceptance signal, so this test is exercising backend emission details rather than just successful compilation.
