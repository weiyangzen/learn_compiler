# Chunk Research: chunk_9d0b17d64450_0003

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml`
Line range: 14865-15327

## Scope

This chunk is the final slice of the shared ARM NEON YAML specification consumed by `stdarch-gen-arm`. It starts in the middle of the fp16 `vbsl` bitwise-select entry and then covers complete entries for unsigned `vbsl`, signed and unsigned `vorn`, lane extraction, scalar/vector duplication, `vmov_n` aliases, `p128` pointer load/store helpers, a restricted 64-bit `vext` case, and `vrev16`/`vrev32`/`vrev64` byte-order permutation intrinsics. The requested line range ends at the final line of the source file, on the `vrev*` compose expression.

This is declarative generator input rather than executable Rust. Each YAML item describes one template-driven intrinsic family using placeholders such as `{type[0]}`, `{neon_type[1]}`, and `{type[4]}`; the generator expands those templates across each `types` row into Rust intrinsic functions and tests.

## APIs And Data Defined

- The opening lines continue the fp16 `Bitwise Select` entry for `vbslq_f16` and `vbsl_f16`. The visible rows use masks of `uint16x8_t` or `uint16x4_t`, `float16x*_t` data vectors, and an all-ones signed integer vector constant for bit inversion.
- A complete unsigned `Bitwise Select` family defines `vbslq_u8`, `vbslq_u16`, `vbslq_u32`, `vbslq_u64`, `vbsl_u8`, `vbsl_u16`, `vbsl_u32`, and `vbsl_u64`.
- Two `Vector bitwise inclusive OR NOT` families define signed `vorn_s8` through `vornq_s64` and unsigned `vorn_u8` through `vornq_u64`.
- The main `vget_lane_*` family defines lane extraction from 8-, 16-, 32-, 64-bit, polynomial, and f32 vector types using `static_defs: ['const IMM5: i32']`. It includes q and non-q variants except for the one-lane 64-bit vectors handled by a following special case.
- The one-lane 64-bit `vget_lane_u64`, `vget_lane_p64`, and `vget_lane_s64` family accepts the same `IMM5` const generic but asserts it equals zero.
- A private VFP4-only f32 duplication helper family defines `vdup_n_f32_vfp4` and `vdupq_n_f32_vfp4`. It is marked `visibility: private` and gated with `target_feature(enable = "vfp4")` on ARM.
- `vget_high_*` and `vget_low_*` families split 128-bit vectors into lower or upper 64-bit halves. There are special 64-bit single-lane result entries using `simd_extract!` and broader 8-, 16-, 32-, and f32 entries using `simd_shuffle!`.
- `vdupq_n_*` and `vdup_n_*` define scalar splat intrinsics for signed, unsigned, f32, and polynomial vectors across 64-bit and 128-bit vector widths.
- `vmov_n_*` and `vmovq_n_*` define move/immediate aliases that delegate to the corresponding `vdup_n_*` or `vdupq_n_*` intrinsic.
- `vldrq_p128` and `vstrq_p128` provide unsafe pointer load/store wrappers for `p128` through `* const p128` and `* mut p128`.
- Restricted 64-bit `vext_s64` and `vext_u64` entries accept `const N: i32` but assert `N == 0` and return the first input vector `a`; `_b` is deliberately unused in this special case.
- The final `vrev*` family defines element-reversal permutations for signed, unsigned, polynomial, and f32 vectors, covering `vrev16`, `vrev32`, and `vrev64` instruction forms where valid.

## Control Flow

The YAML itself has no runtime control flow, but its `compose` arrays describe generated function bodies:

- `vbsl` computes `(a & b) | ((a ^ all_ones) & c)` with transmutation where the mask type and payload type differ. The all-ones vector is bound through a `Let` named `not`.
- Signed `vorn` computes `a | (b ^ all_ones)` directly, while unsigned `vorn` transmutes the all-ones signed vector before XORing with `b`.
- `vget_lane_*` first emits a const-generic range assertion, then extracts the selected lane through `simd_extract!`. The main family uses `static_assert_uimm_bits!` with a bit width from the `types` row; the one-lane 64-bit family uses `static_assert!(IMM5 == 0)`.
- Private VFP4 f32 duplication and public `vdup_n_*` return vector `::splat(value)` expressions directly as symbols.
- `vmov_n_*` entries are thin generated wrappers that call the corresponding duplication intrinsic with `value`.
- `vget_high_*` and `vget_low_*` either build one-lane wrapper vectors around `simd_extract!` results or use `simd_shuffle!` masks to select the high/low half.
- `vldrq_p128` lowers to `*a`; `vstrq_p128` lowers to `*a = b`; both generated functions are unsafe because they dereference raw pointers.
- The 64-bit `vext_*` special case validates the immediate and returns `a`, matching the only legal extraction offset for a single-lane 64-bit vector.
- `vrev*` lowers to `simd_shuffle!(a, a, mask)`, with the mask supplied by each type row.

## State And Data Effects

- Most generated intrinsics are pure vector value transforms. They take vector or scalar inputs and return a new vector/scalar without mutating memory.
- `vldrq_p128` reads from caller-provided raw memory, and `vstrq_p128` writes to caller-provided raw memory. Their safety metadata marks them unsafe under the `neon` safety group.
- Const generic immediates (`IMM5` and `N`) become compile-time state that controls lane selection or validates the single legal extraction case.
- `big_endian_inverse: true` appears on lane extraction, high/low extraction, and reversal entries. Since `auto_big_endian: true` is enabled at the top of this spec file, the generator attempts to synthesize alternate big-endian implementations for these intrinsic variants.
- `assert_instr` attributes encode test expectations for generated assembly, including ARM mnemonics such as `vbsl`, `vorn`, `vmov`, `vdup.*`, `vrev*`, and AArch64/ARM64EC alternatives such as `bsl`, `orn`, `dup`, `ext`, `fmov`, and `rev*`.

## Dependencies

- This chunk depends on YAML anchors defined near the top of `arm_shared.spec.yml`, including `*neon-v7`, `*neon-fp16`, `*neon-not-arm-stable`, `*neon-not-arm-stable-fp16`, `*neon-cfg-arm-unstable`, `*test-is-arm`, `*neon-target-aarch64-arm64ec`, and `*target-not-arm64ec`.
- The generator must understand expression forms documented by `stdarch-gen-arm`, including `Let`, `FnCall`, and `Identifier`, plus symbol modes such as `Symbol` and `UnsafeSymbol`.
- Generated bodies rely on Rust SIMD helper macros/functions referenced by name in the spec: `simd_or`, `simd_and`, `simd_xor`, `transmute`, `simd_extract!`, `simd_shuffle!`, `static_assert!`, and `static_assert_uimm_bits!`.
- The type names in the rows depend on NEON vector wrapper definitions and scalar aliases such as `int8x8_t`, `uint32x4_t`, `float16x8_t`, `poly64x1_t`, `p8`, `p16`, `p64`, and `p128`.
- Stability and cfg behavior depend on the attributes generated from the anchors: non-ARM targets receive stable NEON attributes, ARM receives unstable `stdarch_arm_neon_intrinsics` cfg attributes, fp16 entries use the separate fp16 stability feature, and the fp16 `vbsl` entry is explicitly excluded from `arm64ec`.

## Risks And Invariants

- The requested range begins after the start of the fp16 `vbsl` item. Interpreting lines 14865-14889 alone loses its `name`, `doc`, `arguments`, `return_type`, and `*neon-fp16` attribute lines, which are immediately before this chunk.
- Placeholder indexes are tightly coupled to each `types` row. For example, `vget_lane_*` rows use `{type[4]}` for the immediate bit-width assertion and `{type[5]}` for extraction, while `vrev*` rows use `{type[4]}` as a shuffle mask. Reordering columns would generate incorrect Rust.
- The unsigned `vorn` and mixed-type `vbsl` entries require `transmute` to reconcile signed all-ones constants with unsigned or floating vector payload types. Missing those transmutes would likely break type checking or bit semantics.
- `vget_lane_u64` has two definitions in this slice: a q-vector form in the main lane family and a one-lane non-q form in the special 64-bit family. They are distinct APIs and should not be deduplicated mechanically.
- The one-lane `vext_s64`/`vext_u64` entry is marked unsafe even though it only returns `a`; this matches the surrounding intrinsic API contract and const-immediate checking, not the body alone.
- `p128` load/store docs say "Store SIMD&FP register (immediate offset)" for both load and store entries, which may be inherited or imprecise documentation. The generated behavior is raw pointer dereference/assignment, so safety documentation elsewhere matters.
- `big_endian_inverse` is a generation-time invariant for lane ordering. Any change to `simd_extract!` indexes or shuffle masks must be checked against the generator's automatic big-endian rewriting, not only little-endian output.
- The private VFP4 duplication helpers exist for FMA codegen behavior noted in the local comment. Removing them because they duplicate public `vdup_n_f32` semantics could regress inlining/code generation for VFP4 functions.
- Instruction assertions differ by target family. ARM tests expect legacy mnemonics such as `vdup.32`, while AArch64/ARM64EC tests expect aliases such as `dup`, `fmov`, `ext`, or `rev*`; those strings are part of generated test behavior.

## Unresolved Cross-Chunk References

- Lines before 14865 contain the start of the fp16 `vbsl` entry and the preceding non-fp16 mixed-type `vbsl` family. Full interpretation of the first visible compose block requires that earlier context.
- The anchors, global `arch_cfgs`, and `auto_big_endian` setting are outside the requested line range, though they directly affect every entry here.
- The Rust generator implementation that expands `types`, `neon_type`, `compose`, safety metadata, endianness rewrites, and tests is outside this chunk.
- The generated Rust output is not shown here, so exact emitted function signatures, cfg attributes, doc comments, and test modules must be confirmed from generator output or generated files.
- The consumers of private helpers such as `vdup_n_f32_vfp4` are outside this chunk; the comment references FMA intrinsics but does not show the call sites.
