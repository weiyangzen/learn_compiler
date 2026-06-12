# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/neon-constants.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/neon-constants.h` is a shared helper header used by neighboring tests to centralize neon constants constants, macros, or declarations.

## Important APIs/Data Structures
- Preprocessor macros: `ELEM`.
- Vector or lane-oriented types referenced: `int32x4_t, int32x4x2_t, int32x4x3_t, float32x4x2_t, int32x2_t, int32x2x2_t`.

## Control Flow
This header contributes control flow indirectly. Its macros and declarations are expanded inside companion source files, so the interesting sequencing happens when those tests instantiate the helpers and let the compiler fold, lower, or validate the generated code.

## Dependencies
Included headers: `"arm_neon.h"`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_neon.h"`.

## Risks
The main risk is silent drift between the source intent and the backend behavior if the embedded expectations are too narrow.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
