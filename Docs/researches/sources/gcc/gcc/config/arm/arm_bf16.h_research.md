# Research: sources/gcc/gcc/config/arm/arm_bf16.h

## Purpose
`arm_bf16.h` exposes a very small Arm BF16 intrinsic interface for converting between the user-visible `__bf16` type and `float`.

## Important APIs/Data Structures
- `typedef __bf16 bfloat16_t;`
- `typedef float float32_t;`
- `vcvtah_f32_bf16(bfloat16_t)` converts BF16 to `float32_t` via `__builtin_neon_vbfcvtbf`.
- `vcvth_bf16_f32(float32_t)` converts `float32_t` to BF16 via `__builtin_neon_vbfcvtsf`.

## Control Flow
- The header is a thin wrapper layer: define public typedefs, then provide two always-inline conversion functions.
- No local feature-gating exists in this file; it assumes inclusion only in an environment where the underlying type and builtins are valid.

## Dependencies
- Depends on compiler support for the `__bf16` type.
- Depends on GCC NEON builtins `__builtin_neon_vbfcvtbf` and `__builtin_neon_vbfcvtsf`.
- Uses `extern "C"` guards for C++.

## Integration Points
- User code includes this header to access BF16 scalar conversion intrinsics.
- Backend builtin/type initialization must provide the `__bf16` type and matching builtin semantics.
- `arm.h` contains BF16 target capability flags that are conceptually upstream of safe use of these wrappers.

## Risks
- Because the file itself does not gate on a BF16 feature macro, incorrect inclusion context can shift failures from preprocessing to type/builtin resolution.
- The interface is intentionally narrow; consumers needing vector or arithmetic BF16 support must rely on other headers or builtins.

## Test/Build Signals
- Successful compilation requires `__bf16` and the two NEON builtins to be recognized.
- Minimal tests should cover both conversion directions and confirm the public typedef names match ACLE expectations.
- Negative build coverage should verify the header is not exposed in unsupported target modes by the surrounding include strategy.
