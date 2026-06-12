# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/strcmpopt_6.c

## Purpose
This file is a guarded inlining test for `__builtin_memcmp`. It verifies that GCC does not inline the compare when the requested length is larger than the known size of one operand.

## Important APIs/Data Structures
- Named functions in this file: `f1`, `f2`, `main`.
- Key callable APIs are builtins `__builtin_memcmp`, `__builtin_abort`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 conditional check(s), 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2 -Wno-stringop-overread`.
- Final verification: 1 assembler count check(s).
