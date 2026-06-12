# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/neon-vect5.c

## Purpose
Test AAPCS layout (VFP variant for Neon types). In context, `sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/neon-vect5.c` is a target-specific aapcs test for the ARM GCC backend.

## Important APIs/Data Structures
- Preprocessor macros: `VFP, NEON, TESTFILE`.
- Vector or lane-oriented types referenced: `int32x4_t, float32x4x2_t, int32x4x2_t`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `none` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `"neon-constants.h", "abitest.h"`. Option bundles injected by the testsuite: `arm_neon`. Effective-target prerequisites: `arm_hard_vfp_ok, arm_neon_ok, arm_neon_hw, arm32`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"neon-constants.h", "abitest.h"`.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move.

## Test/Build Signals
- `dg-do`: `run { target arm_eabi }`.
- `dg-add-options`: `arm_neon`.
- `dg-require-effective-target`: `arm_hard_vfp_ok, arm_neon_ok, arm_neon_hw, arm32`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
