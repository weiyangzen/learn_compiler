# Research: sources/gcc/gcc/config/i386/keylockerintrin.h

## Purpose
This header exposes Intel Key Locker and Wide Key Locker intrinsics through inline wrappers. It is intended to be included through `immintrin.h` and provides key loading, key encoding, and AES operation helpers backed by Key Locker instructions.

## Important APIs/Data Structures
Primary APIs are `_mm_loadiwkey`, `_mm_encodekey128_u32`, `_mm_encodekey256_u32`, `_mm_aesdec128kl_u8`, `_mm_aesdec256kl_u8`, `_mm_aesenc128kl_u8`, `_mm_aesenc256kl_u8`, and the wide variants `_mm_aesdecwide*` and `_mm_aesencwide*`. The header uses `__m128i` arrays and pointer-based operands rather than defining new data structures.

## Control Flow
Compile-time guards reject direct inclusion unless `immintrin.h` has been included first. Two separate target-enabling regions, `kl` and `widekl`, wrap the corresponding inline builtin calls and are automatically pushed/popped if the features are not already enabled.

## Dependencies
It depends on `immintrin.h` for type availability and on builtins such as `__builtin_ia32_loadiwkey` and `__builtin_ia32_aesencwide256kl_u8`. Feature macros `__KL__` and `__WIDEKL__` determine whether extra `#pragma GCC target` scopes are needed.

## Integration Points
This header extends the x86 intrinsic surface for code that uses platform-managed AES keys. It integrates with the generic intrinsic umbrella and with backend builtin lowering for the Key Locker instruction set.

## Risks
These instructions are hardware-specific and security-sensitive, so accidentally exposing them without correct feature checks can lead to runtime illegal instructions. The pointer-based state arguments also make ABI and alignment expectations part of correct usage.

## Test/Build Signals
Compile tests should validate inclusion through `immintrin.h`, feature gating for `kl` and `widekl`, and correct signature visibility. Runtime tests would need supported hardware or emulation to verify the AES and key-encoding paths.
