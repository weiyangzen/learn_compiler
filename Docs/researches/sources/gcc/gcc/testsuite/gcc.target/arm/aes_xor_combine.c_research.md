# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aes_xor_combine.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/aes_xor_combine.c` is a compile-only ARM code-generation test for aes xor combine. It uses DejaGnu directives and assembly scans to pin down backend behavior under none.

## Important APIs/Data Structures
- Defined functions: `foo_key_0, foo_data_0`.
- Preprocessor macros: `AESE, AESD`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo_key_0, foo_data_0). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Included headers: `<arm_neon.h>`. Option bundles injected by the testsuite: `arm_crypto`. Effective-target prerequisites: `arm_crypto_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_crypto`.
- `dg-require-effective-target`: `arm_crypto_ok`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
