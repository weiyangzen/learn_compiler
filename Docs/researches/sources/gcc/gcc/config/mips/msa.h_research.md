# Research: sources/gcc/gcc/config/mips/msa.h

## Purpose
This header exposes GCC’s MIPS MSA intrinsic interface to C/C++ code. It provides vector typedefs and maps user-facing `__msa_*` intrinsic names onto GCC builtin implementations, but only when `__mips_msa` is defined.

## Important APIs/data structures
- Vector typedef families:
  - Signed and unsigned integer vectors: `v16i8`, `v16u8`, `v8i16`, `v8u16`, `v4i32`, `v4u32`, `v2i64`, `v2u64`
  - Floating-point vectors: `v4f32`, `v2f64`
  - Alternate alignment forms such as `_b`, `_h`, `_w`, `_d`
- Hundreds of macro aliases like `#define __msa_sll_b __builtin_msa_sll_b`, `__msa_ld_*`, `__msa_st_*`, arithmetic, compare, saturating, shuffle, fixed-point, and floating-point operation wrappers.
- The public API is entirely macro-based; there are no functions or structs.

## Control flow
The file’s control flow is compile-time gating:
1. Include guard `_MSA_H` prevents duplicate definition.
2. `#if defined(__mips_msa)` enables the API only when the target/compiler configuration already advertised MSA support.
3. When active, typedefs establish the ABI-visible vector types and macro aliases map each intrinsic name to a backend builtin.
4. User code invokes `__msa_*` names, and GCC lowers them via the corresponding builtins.

## Dependencies
- Depends on the compiler defining `__mips_msa`.
- Depends on GCC supporting the referenced builtin namespace `__builtin_msa_*`.
- Uses GCC vector attributes like `vector_size` and `aligned`, so it is GCC-target-specific rather than a generic portable SIMD header.

## Integration points
- Front-end integration: source code includes this header to access MSA intrinsics with stable typedef names.
- Backend integration: every macro forwards directly to a MIPS builtin, so correctness depends on the MIPS backend recognizing and lowering those builtins.
- Target integration: availability is driven by the builtin macro `__mips_msa`, which is typically emitted by MIPS target builtin logic such as `mips.h`.

## Risks
- The header provides no fallback behavior when `__mips_msa` is absent; code that assumes unconditional availability will fail to compile.
- Since aliases are pure macros, misuse of argument types or immediates is diagnosed by builtin handling rather than by wrapper logic.
- Alignment-suffixed typedefs expose weaker alignment variants; incorrect use can hide layout assumptions or performance issues in user code.
- Any mismatch between builtin availability and `__mips_msa` definition would break the contract immediately.

## Test/build signals
- Successful preprocessing/compilation with `__mips_msa` enabled is the primary signal.
- Type-checking coverage should include loads/stores, arithmetic, compares, lane operations, and floating-point MSA builtins to ensure typedefs and macro aliases remain valid.
- Build failures tend to be direct and early: undefined builtins, missing `__mips_msa`, or incompatible vector attribute handling.
