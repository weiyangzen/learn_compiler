# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/align4.c

## Purpose
Test AAPCS layout (alignment) - passing vectors in GPRs. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/align4.c` is a target-specific aapcs test for the ARM GCC backend.

## Important APIs/Data Structures
- Preprocessor macros: `TESTFILE, PCSATTR`.
- Named data structures or aliases: `unalignedvec`.
- Vector or lane-oriented types referenced: `int32x2_t`.
- GCC attributes that materially affect behavior: `pcs("aapcs", aligned (4`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `none` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `<arm_neon.h>, "abitest.h"`. Direct compile options: `"-O"`. Option bundles injected by the testsuite: `arm_neon`. Effective-target prerequisites: `arm32, arm_neon_ok, arm_neon_hw`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"abitest.h"`.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `run { target arm_eabi }`.
- `dg-options`: `"-O"`.
- `dg-add-options`: `arm_neon`.
- `dg-require-effective-target`: `arm32, arm_neon_ok, arm_neon_hw`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
