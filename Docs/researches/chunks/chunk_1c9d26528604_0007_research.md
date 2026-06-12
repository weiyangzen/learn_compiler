# Chunk Research: chunk_1c9d26528604_0007

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 41932-49242

## Scope

This chunk covers the tail of the reciprocal estimate group, the reciprocal-step group, a large generated block of NEON vector reinterpret casts, and the beginning of the `vrev16*` byte-lane reversal group. It starts inside the attributes for `vrecpe_u32` and ends after the documentation line for `vrev16q_u8`, before that function's full declaration/body appears.

## APIs

- Reciprocal estimate wrappers:
  - `vrecpe_u32(uint32x2_t) -> uint32x2_t`
  - `vrecpeq_u32(uint32x4_t) -> uint32x4_t`
- Reciprocal-step wrappers:
  - `vrecps_f16(float16x4_t, float16x4_t) -> float16x4_t`
  - `vrecpsq_f16(float16x8_t, float16x8_t) -> float16x8_t`
  - `vrecps_f32(float32x2_t, float32x2_t) -> float32x2_t`
  - `vrecpsq_f32(float32x4_t, float32x4_t) -> float32x4_t`
- Reinterpret cast wrappers:
  - `vreinterpret*` and `vreinterpretq*` functions converting between equal-width NEON vector representations.
  - Covered families include conversions among `float16x{4,8}_t`, `float32x{2,4}_t`, signed integer vectors, unsigned integer vectors, polynomial vectors `poly8`, `poly16`, `poly64`, and AES polynomial aggregate `p128`.
  - The fp16 reinterpret APIs are gated away from `arm64ec` with `#[cfg(not(target_arch = "arm64ec"))]`.
  - The `p128`-based reinterpret APIs require stronger feature gates in some cases, especially `#[target_feature(enable = "neon,aes")]` for `p128` inputs or outputs near the end of the reinterpret block.
- Reversal wrappers begun in this chunk:
  - `vrev16_p8`, `vrev16_s8`, `vrev16_u8`
  - `vrev16q_p8`, `vrev16q_s8`
  - The chunk includes only the documentation and initial attributes for `vrev16q_u8`.

## Control Flow

- The reciprocal APIs are thin safe public wrappers around local `unsafe extern "unadjusted"` LLVM intrinsic declarations. The only runtime action is a direct call to the declared backend intrinsic.
- `vrecpe_u32`/`vrecpeq_u32` select LLVM symbol names by architecture:
  - ARM: `llvm.arm.neon.vrecpe.v2i32` / `llvm.arm.neon.vrecpe.v4i32`
  - AArch64 or Arm64EC: `llvm.aarch64.neon.urecpe.v2i32` / `llvm.aarch64.neon.urecpe.v4i32`
- `vrecps_*` similarly map to ARM `llvm.arm.neon.vrecps.*` or AArch64 `llvm.aarch64.neon.frecps.*` symbols.
- Reinterpret wrappers are direct `unsafe { transmute(a) }` bodies. They have no branches, no loops, and no computation beyond bit reinterpretation.
- The `vrev16*` functions are split by target endian:
  - Little-endian versions apply one `simd_shuffle!` to swap adjacent byte lanes.
  - Big-endian versions reverse the whole vector, apply the adjacent-byte swap, then reverse the result back. This three-shuffle pattern preserves the logical Arm intrinsic semantics under big-endian lane layout.

## State

- No persistent state, global variables, heap allocation, mutation outside local temporaries, or side effects are introduced.
- Local state appears only in big-endian `vrev16*` implementations as temporary `let a` and `let ret_val` values between `simd_shuffle!` calls.
- All API behavior depends on compile-time configuration attributes rather than runtime state.

## Dependencies

- NEON vector typedefs from surrounding module context: `uint32x2_t`, `uint32x4_t`, `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, integer vector aliases, polynomial vector aliases, and `p128`.
- `core::mem::transmute` or equivalent imported `transmute` symbol from the surrounding file for reinterpret casts.
- `simd_shuffle!` macro for `vrev16*` lane permutation.
- Rust target attributes and stability gates:
  - `#[target_feature(enable = "neon")]`
  - `#[target_feature(enable = "neon,fp16")]`
  - `#[target_feature(enable = "neon,aes")]`
  - ARM-specific `#[cfg_attr(target_arch = "arm", target_feature(enable = "v7"))]` or `v8`
  - Stability split between non-ARM stable `neon_intrinsics` / `stdarch_neon_fp16` and ARM unstable `stdarch_arm_neon_intrinsics`.
- Test-only `assert_instr` attributes expect instruction mnemonics such as `vrecpe`, `urecpe`, `vrecps`, `frecps`, `nop`, and `rev16`.
- Backend dependency on LLVM NEON intrinsic names for reciprocal operations.

## Risks

- This is generated code with many mechanically similar signatures; the main risk is a mismatched source or destination vector type in a `transmute` wrapper. Such a mismatch could silently produce the wrong public ABI or fail compilation if sizes differ.
- The `unsafe extern "unadjusted"` declarations are tightly coupled to LLVM intrinsic names and vector signatures. Any backend rename or signature change would break these wrappers.
- `transmute` assumes equal-sized vector representations. That is intended for NEON reinterpret intrinsics, but correctness depends on the vector typedef layout contract outside this chunk.
- `p128` conversions are especially sensitive to feature gating. Some use only `neon`/`v7`, while the final `p128` input/output conversions use `neon,aes`/`v8`; inconsistent gating would create availability or codegen mismatches across targets.
- Big-endian `vrev16*` behavior depends on the generated reverse/swap/reverse shuffle masks. Any mask typo would be architecture-specific and easy to miss on common little-endian test hosts.
- `arm64ec` exclusions for fp16 reinterpret and reciprocal-step fp16 APIs mean callers may see target-specific API surface differences.

## Unresolved Cross-Chunk References

- Lines before 41932 contain the documentation and preceding context for `vrecpe_u32`; this chunk starts at its `cfg_attr` block.
- The file-level imports/aliases for vector types, `p128`, `transmute`, and `simd_shuffle!` are outside this chunk.
- The generator source that produced this repetitive API matrix is outside this chunk; this report only describes the generated output.
- The `vrev16q_u8` API begins at line 49242 with documentation and continues in the next chunk. Its function attributes, endian-split implementations, and shuffle masks need next-chunk review.
- Later `vrev16`, `vrev32`, `vrev64`, and additional reversal families are likely adjacent but not visible here.
