# Research: sources/gcc/gcc/config/aarch64/arm_private_neon_types.h

## Purpose
Supplies AArch64 NEON typedef aliases used by the public Arm intrinsic headers. It centralizes the C names for scalar, polynomial, bfloat16, FP8-vector, and fixed-size vector builtin types.

## Important APIs/Data Structures
The file is almost entirely typedefs: `int8x8_t` through `uint64x2_t`, polynomial types like `poly8_t` and `poly128_t`, FP8 vectors `mfloat8x8_t` and `mfloat8x16_t`, scalar aliases `float16_t`/`float32_t`/`float64_t`, and bfloat16 vectors `bfloat16x4_t`/`bfloat16x8_t`.

## Control Flow
There is no runtime flow. A preprocessing guard rejects direct inclusion unless one of the public intrinsic umbrella headers has already set the expected macro.

## Dependencies
Relies on compiler-provided builtin vector/scalar types such as `__Int8x8_t`, `__Poly64x2_t`, `__Mfloat8x16_t`, and `__Bfloat16x8_t`. It is intended to be reached from `arm_neon.h`, `arm_sve.h`, or `arm_sme.h`.

## Integration Points
These typedef names are the C surface consumed by user code and by the compiler's intrinsic headers. Any builtin declarations emitted by GCC for NEON/SVE/SME must match these aliases exactly.

## Risks
This header is a type contract layer, so incompatibility with backend builtin types or public header expectations would break large amounts of intrinsic code. Because the names are standardized, ABI-visible mistakes would be costly.

## Test/Build Signals
Compile-time header tests are the primary signal: successful inclusion, typechecking of intrinsic prototypes, and use of standard NEON names. There is no standalone execution path.
