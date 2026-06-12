# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/crc_hf_1.c

## Purpose
Test that using an Armv8-a hard-float target doesn't break CRC intrinsics. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/crc_hf_1.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `<arm_acle.h>`. Option bundles injected by the testsuite: `arm_arch_v8a_crc_hard`. Effective-target prerequisites: `arm_arch_v8a_crc_hard_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_arch_v8a_crc_hard`.
- `dg-require-effective-target`: `arm_arch_v8a_crc_hard_ok`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
