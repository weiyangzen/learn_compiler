# Research: sources/gcc/gcc/testsuite/gcc.target/arm/arm-soft-strd-even.c

## Purpose
Check that we don't try to emit STRD in ARM state with odd starting register. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/arm-soft-strd-even.c` is a target-specific intrinsic test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Named data structures or aliases: `struct S`.
- Builtins or intrinsics under test: `__builtin_alloca`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-O2 -marm -mfloat-abi=soft"`. Effective-target prerequisites: `arm_arm_ok`. Skip conditions: `"do not override -mfloat-abi" { *-*-* } { "-mfloat-abi=*" } {"-mfloat-abi=soft" }`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-O2 -marm -mfloat-abi=soft"`.
- `dg-require-effective-target`: `arm_arm_ok`.
- `dg-skip-if`: `"do not override -mfloat-abi" { *-*-* } { "-mfloat-abi=*" } {"-mfloat-abi=soft" }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
