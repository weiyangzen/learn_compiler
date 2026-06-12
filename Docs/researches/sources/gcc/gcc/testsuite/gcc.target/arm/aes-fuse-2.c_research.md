# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aes-fuse-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/aes-fuse-2.c` is a compile-only ARM code-generation test for aes fuse 2. It uses DejaGnu directives and assembly scans to pin down backend behavior under none.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Preprocessor macros: `AESD, AESIMC`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 2 assembly-related scans.

## Dependencies
Included headers: `<arm_neon.h>`. Option bundles injected by the testsuite: `arm_crypto, arm_cpu_cortex_a53`. Effective-target prerequisites: `arm_crypto_ok, arm_cpu_cortex_a53_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_crypto, arm_cpu_cortex_a53`.
- `dg-require-effective-target`: `arm_crypto_ok, arm_cpu_cortex_a53_ok`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 1 counted scans, 1 negative scans, and 0 function-body regex checks.
