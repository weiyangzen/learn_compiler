# Chunk Research: chunk_eae623345022_0010

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 62393-69463

## Scope and Boundaries

This chunk is a generated ARM NEON intrinsic section. It begins in the middle of the `vst3q_s8` documentation/attribute block and ends inside the big-endian implementation of `vuzpq_u32`, before that function's return-value endian reordering and closing brace. Neighboring chunks are needed for the full leading docs for `vst3q_s8` and the remainder of `vuzpq_u32` plus later `vuzp` variants.

Major API families in this range:

- `vst3*` and `vst4*`: unsafe interleaving store intrinsics, including lane forms and signed/unsigned/polynomial aliases.
- `vstrq_p128`: unsafe direct store of a 128-bit polynomial scalar.
- `vsub*`, `vsubhn*`, `vsubl*`, `vsubw*`: vector subtract, high-narrow subtract, long subtract, and wide subtract.
- `vsudot*`, `vusdot*`, `vusmmlaq_s32`: I8MM mixed signed/unsigned dot product and matrix multiply-accumulate helpers.
- `vtbl*` and `vtbx*`: ARM-only table lookup and extended table lookup helpers.
- `vtrn*`: transpose helpers for float, signed, unsigned, and polynomial vectors.
- `vtst*`: bitwise test-nonzero compare helpers.
- `vuzp*`: unzip helpers through the start of the big-endian `vuzpq_u32` implementation.

## APIs and Behavior

The `vst3`/`vst4` groups expose unsafe pointer-writing APIs. On non-`arm` targets many full-register signed/floating store forms delegate to `crate::core_arch::macros::interleaving_store!`, with element type, lane count, structure count, pointer, and tuple argument. On `arm`, many store forms call LLVM intrinsics via `unsafe extern "unadjusted"` declarations such as `llvm.arm.neon.vst4.p0.v8i16`; on AArch64-style targets, f16 and lane variants use `llvm.aarch64.neon.st3lane...`/`st4lane...` naming and pass vector operands before the pointer.

Unsigned and polynomial store APIs are mostly thin aliases over signed implementations using `transmute`, for example `vst3_u8 -> vst3_s8`, `vst4q_p16 -> vst4q_s16`, and p64/u64 forms through `vst3_s64` or `vst4_s64`. The 64-bit 3- and 4-structure stores are special-cased as `core::ptr::write_unaligned(a.cast(), b)` and have `assert_instr(nop)`, so they model layout storage rather than a dedicated NEON store instruction.

Lane stores use `const LANE: i32`, `#[rustc_legacy_const_generics]`, and `static_assert_uimm_bits!` to enforce lane immediate width. The bit width tracks the vector lane count: 1 bit for 2 lanes, 2 bits for 4 lanes, and 3 bits for 8 or 16 byte lanes. ARM versions pass `LANE` as `i32` plus an element-size immediate, while non-ARM versions pass `LANE as i64` into AArch64 LLVM intrinsics.

Plain `vsub*` APIs are safe wrappers around `unsafe { simd_sub(a, b) }` for f16, f32, signed integer, and unsigned integer vectors. The f16 variants require `neon,fp16`, are excluded on `arm64ec`, and are stable on non-ARM under `stdarch_neon_fp16`.

`vsubhn_*` computes high-narrow subtract by subtracting wide vectors, shifting right by half the source width, and `simd_cast`ing to the narrower vector type. `vsubhn_high_*` calls the corresponding `vsubhn_*`, then appends it to the supplied low half via `vcombine_*`. `vsubl_*` widens both inputs with `simd_cast` before subtracting; `vsubw_*` subtracts a widened narrow operand from an already-wide accumulator.

The I8MM dot-product lane helpers reinterpret the lane-source vector into 32-bit lanes, duplicate the selected lane with `vdup_lane*` or `vdup_laneq*`, reinterpret back to 8-bit lanes, then call the vector form (`vusdot_s32`/`vusdotq_s32`) or the opposite signedness wrapper. `vusdot_s32` and `vusdotq_s32` call LLVM `usdot` intrinsics directly on little endian; big-endian variants reverse input lanes, call the same intrinsic, then reverse the accumulated output. `vusmmlaq_s32` is a direct LLVM `usmmla` wrapper.

`vtbl1` through `vtbl4` and `vtbx1` through `vtbx4` define private ARM-only signed helper functions backed by `llvm.arm.neon.vtbl*`/`vtbx*`, then expose signed, unsigned, and polynomial public wrappers. Non-signed wrappers use `transmute` around the signed helpers. `vtbx4_s8` has separate little- and big-endian implementations; the big-endian path reverses `a`, every table vector, and `c`, calls the helper, then reverses the result.

`vtrn*` and `vuzp*` are implemented with `simd_shuffle!` plus `transmute` into `*x2_t` tuple structs. Every covered `vtrn`/`vuzp` family has little-endian and big-endian definitions. Little-endian paths use direct shuffle masks. Big-endian paths reverse each input vector first, apply the same logical shuffle, then reverse each result field before returning.

`vtst*` APIs compute `(a & b) != 0` lane-wise. They use `simd_and`, construct a zero vector of the matching scalar type, `transmute` it to the public vector type where needed, and return the unsigned mask vector from `simd_ne`.

## Control Flow and State

The functions are stateless generated wrappers. Control flow is local and branch-free at runtime; variation is selected by `cfg` and `cfg_attr` at compile time for target architecture, endianness, feature availability, test instruction assertions, stability attributes, and `arm64ec` exclusions. Most functions either:

- call a macro or LLVM intrinsic directly,
- adapt public type variants by `transmute` and delegate to a base signed implementation,
- compose lower-level intrinsics such as `vsubhn_*` plus `vcombine_*`,
- or build explicit SIMD shuffle masks for transpose/unzip/endian correction.

The only memory mutation in this chunk occurs in unsafe store APIs writing through caller-provided raw pointers (`vst3*`, `vst4*`, `vstrq_p128`) and the internal local mutation of tuple fields in big-endian shuffle implementations.

## Dependencies

This chunk depends on vector aliases and tuple structs defined elsewhere, including `int*`, `uint*`, `float*`, `poly*`, `p8`, `p16`, `p64`, `p128`, and f16 vector types. It also relies on:

- `crate::core_arch::macros::interleaving_store!`
- `static_assert_uimm_bits!`
- `simd_sub`, `simd_shr`, `simd_cast`, `simd_and`, `simd_ne`, and `simd_shuffle!`
- `transmute`
- `core::ptr::write_unaligned`
- helper intrinsics outside or across chunk boundaries such as `vcombine_*`, `vreinterpret*`, `vdup_lane*`, `vdup_laneq*`, `vusdot*`, and previously defined base `vst3*` functions
- LLVM NEON symbols declared in local `unsafe extern "unadjusted"` blocks

## Risks and Edge Cases

The pointer store APIs are unsafe and inherit raw-pointer risks: invalid, dangling, misaligned where not explicitly unaligned, or undersized destinations can cause undefined behavior. The direct `*a = b` in `vstrq_p128` additionally requires the destination pointer to satisfy Rust assignment requirements for `p128`.

The generated duplicate function names are separated by mutually exclusive `cfg` attributes, but edits that disturb those guards could create duplicate definitions or missing target coverage. This is especially delicate for functions split by `target_arch = "arm"` vs `not(target_arch = "arm")`, `target_endian`, and `arm64ec`.

Lane APIs rely on compile-time lane immediates. Any mismatch between `static_assert_uimm_bits!`, vector width, LLVM intrinsic signature, and the documented Arm intrinsic would either reject valid lanes or allow invalid immediates.

The signed/unsigned/polynomial aliases depend on layout equivalence across vector tuple wrapper types. These `transmute` chains are compact but make representation changes in type definitions risky.

Big-endian implementations are mask-heavy and easy to regress. The table lookup, dot-product, transpose, and unzip paths manually reverse inputs and outputs to preserve architectural lane semantics.

The line range ends before `vuzpq_u32` is complete, so local review cannot confirm that the big-endian path finishes with the expected field reversals and `ret_val` return without looking into the next chunk.

## Unresolved Cross-Chunk References

- Leading documentation and possibly attributes for `vst3q_s8` begin before line 62393.
- Base store functions used by aliases, such as some `vst3_s8`/`vst3q_s8` context and earlier `vst3_f32` variants, are partially outside this chunk.
- `vuzpq_u32` big-endian implementation continues after line 69463.
- Definitions of vector tuple types, scalar polynomial types, SIMD helpers/macros, and LLVM symbol expectations are outside this generated slice.
- Some called helpers (`vcombine_*`, `vreinterpret*`, `vdup*`, and related dot-product/vector conversion functions) are defined elsewhere in the same oversized file and should be correlated by adjacent chunk reports.
