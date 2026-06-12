# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/pacbti-m-predef-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/pacbti-m-predef-2.c` checks ARM ACLE support for pacbti m predef 2, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `main`.
- Builtins or intrinsics under test: `__builtin_abort`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Direct compile options: `"-mbranch-protection=bti+pac-ret+leaf -mfloat-abi=hard"`. Option bundles injected by the testsuite: `arm_arch_v8_1m_main_pacbti`. Effective-target prerequisites: `arm_arch_v8_1m_main_pacbti_link, mbranch_protection_ok, arm_pacbti_hw`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-mbranch-protection=bti+pac-ret+leaf -mfloat-abi=hard"`.
- `dg-add-options`: `arm_arch_v8_1m_main_pacbti`.
- `dg-require-effective-target`: `arm_arch_v8_1m_main_pacbti_link, mbranch_protection_ok, arm_pacbti_hw`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
