# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/vfp24.c

## Purpose
Test AAPCS layout (VFP variant). In context, `sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/vfp24.c` is a target-specific aapcs test for the ARM GCC backend.

## Important APIs/Data Structures
- Preprocessor macros: `VFP, TESTFILE, PCSATTR`.
- GCC attributes that materially affect behavior: `pcs("aapcs"`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `none` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `"abitest.h"`. Option bundles injected by the testsuite: `arm_fp16_alternative`. Effective-target prerequisites: `arm_hard_vfp_ok, arm_fp16_hw, arm_fp16_alternative_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"abitest.h"`.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `run { target arm_eabi }`.
- `dg-add-options`: `arm_fp16_alternative`.
- `dg-require-effective-target`: `arm_hard_vfp_ok, arm_fp16_hw, arm_fp16_alternative_ok`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
