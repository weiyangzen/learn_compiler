# Chunk Research: chunk_aca55271ddc8_0003

Source path: `sources/gcc/gcc/config/aarch64/arm_neon.h`
Line range: 17397-25981

## Scope Summary

This chunk is a large middle section of the AArch64 NEON intrinsic header. It defines many `__extension__ extern __inline` wrappers, almost all marked `__always_inline__`, `__gnu_inline__`, and `__artificial__`. The wrappers expose ACLE-style NEON APIs and lower them to GCC AArch64 builtins, C vector operations, scalar lane access helpers, or explicit `__builtin_shuffle` masks.

The line range starts inside the tail of the `vnegq_s32` declaration: the return type line is outside this chunk, while the attribute, function name, and body are visible at lines 17397-17401. The range also ends inside the ARMv8.2-A FP16 two-operand block after `vcalt_f16` at lines 25977-25981; the adjacent `vcaltq_f16` definition begins at line 25984 outside this chunk.

## API Families

- Negation and pairwise add: `vnegq_s32`, `vnegq_s64`, `vpadd_*`, `vpaddq_*`, and scalar pairwise reductions `vpadds_f32`, `vpaddd_f64`, `vpaddd_s64`, `vpaddd_u64` appear at lines 17397-17500. These use plain vector unary minus for negation and builtins such as `__builtin_aarch64_faddp*`, `__builtin_aarch64_addp*`, and `__builtin_aarch64_reduc_plus_scal_*`.
- Saturating integer arithmetic: `vqabs*`, `vqadd*`, `vqsub*`, `vqneg*`, `vsqadd*`, and `vuqadd*` cover scalar, vector, signed, unsigned, and mixed signed/unsigned saturating operations. These call `sqabs`, `ssadd`, `usadd`, `sssub`, `ussub`, `sqneg`, `usqadd`, and `suqadd` builtins.
- Saturating doubling multiply families: `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqrdmulh*`, and `vqdmull*` cover vector, high-half, scalar, lane, laneq, and immediate-scalar forms across 16-bit-to-32-bit and 32-bit-to-64-bit variants. These wrappers are direct front ends for `sqdmlal`, `sqdmlsl`, `sqdmulh`, `sqrdmulh`, and `sqdmull` builtins.
- Narrowing and signed-to-unsigned saturation: `vqmovn*`, `vqmovun*`, `vqrshrn*`, `vqrshrun*`, `vqshrn*`, and `vqshrun*` expose saturating, narrowing, rounded, and unsigned-result narrowing conversions.
- Shift and insert/extract operations: `vqrshl*`, `vqshl*`, `vqshlu*`, `vrshl*`, `vrshr*`, `vrsra*`, `vshl*`, `vshr*`, `vsli*`, `vsra*`, and `vsri*` cover variable shifts, immediate shifts, rounded shifts, saturating shifts, long shifts, and shift-accumulate/insert forms. One-lane 64-bit vector variants often construct a vector literal from `__a[0]`/`__b[0]`.
- Table lookup and extension: `vqtbl2/3/4*` and `vqtbx2/3/4*` call q-table builtins directly. Later `vtbx1*` and `vtbx3*` are implemented manually with a range mask, `vtbl*`, and `vbsl*`; `vtbx4*` combines four 64-bit tables into two 128-bit table vectors and dispatches to qtbx2 builtins.
- Bit, reciprocal, reverse, rounding, and square root families: `vrbit*`, `vrecpe*`, `vrecps*`, `vrecpx*`, `vrev16/32/64*`, `vrnd*`, `vrnda*`, `vrndi*`, `vrndm*`, `vrndn*`, `vrndp*`, `vrndx*`, `vrsqrte*`, `vrsqrts*`, and `vsqrt*` appear in the middle of the chunk. Many are direct builtins; some 64-bit single-lane forms use `vget_lane_f64`, `vset_lane_f64`, scalar math builtins, or vector literals.
- Crypto intrinsics: lines 20692-20770 temporarily push target options to `+nothing+sha2`, define SHA1 and SHA256 wrappers (`vsha1cq_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1h_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`, `vsha256hq_u32`, `vsha256h2q_u32`, `vsha256su0q_u32`, `vsha256su1q_u32`), then pop target options.
- Stores: `vst1*`, `vst1q*`, `vst1_lane*`, `vst1q_lane*`, `vst1_x2/x3/x4*`, and interleaved `vst2*`, `vst3*`, `vst4*` occupy lines 21751-23340. They store vectors, lane scalars, structures of vectors, and interleaved structures through AArch64 store builtins or direct scalar assignments for simple 64-bit single-lane cases. `vstrq_p128` stores a `poly128_t` by assignment.
- Transpose, unzip, and zip families: `vtrn1/2*`, aggregate `vtrn*`, `vuzp1/2*`, aggregate `vuzp*`, `vzip1/2*`, and aggregate `vzip*` are implemented with `__builtin_shuffle` masks. Aggregate two-result functions are emitted by the local `__DEFINTERLEAVE` and `__INTERLEAVE_LIST` macros at lines 24354-24382, expanded for `uzp` at line 24927 and `zip` at line 25481, then undefined at lines 25483-25484.
- Test and compare helpers: `vtst*` and scalar `vtstd_*` return all-ones masks when bitwise `a & b` is nonzero. Vector versions use vector comparisons; 64-bit forms use `__AARCH64_INT64_C`/`__AARCH64_UINT64_C` constants.
- ARMv8.2-A FP16 intrinsics: after `#pragma GCC target ("+nothing+simd+fp16")` at lines 25494-25495, the chunk defines one-operand FP16 vector APIs (`vabs_f16`, `vceqz_f16`, zero compares, integer/FP16 conversions with several rounding modes, `vneg_f16`, reciprocal estimate, rounding, rsqrt estimate, sqrt) and begins two-operand FP16 APIs (`vadd_f16`, `vabd_f16`, absolute comparisons `vcage`, `vcagt`, `vcale`, `vcalt`) through line 25981.

## Control Flow

Most functions are straight-line wrappers with a single `return` or store expression. Control flow is limited to:

- Preprocessor target scopes: the SHA block uses `#pragma GCC push_options`, `#pragma GCC target ("+nothing+sha2")`, and `#pragma GCC pop_options`; the FP16 block starts a separate `#pragma GCC push_options`/`target ("+nothing+simd+fp16")` region that continues beyond this chunk.
- Endian branches: `vtrn*`, `vuzp*`, and `vzip*` use repeated `#ifdef __AARCH64EB__` branches to select big-endian versus little-endian shuffle masks.
- Local composition: aggregate transpose/unzip/zip functions call the corresponding `1` and `2` half-result wrappers; `vtbx1*` and `vtbx3*` compute masks and blend old results with table lookup results; `vtbx4*` builds temporary table structures before calling qtbx2 builtins.

There are no loops, dynamic dispatch, heap allocation, or persistent local static state in this chunk.

## State And Data Effects

- Pure arithmetic, conversion, comparison, shuffle, and table wrappers are side-effect-free except for the architectural effects represented by their builtins, such as saturation behavior and immediate operand constraints.
- Store wrappers mutate caller-provided memory through pointer arguments. They cast public scalar pointers to internal `__builtin_aarch64_simd_*` pointer types for builtin stores. Direct scalar stores are used for some single-lane 64-bit and polynomial cases.
- Lane-store wrappers write one extracted element from a vector to memory using `__aarch64_vget_lane_any`; the lane argument is expected to be a compile-time immediate valid for the vector width.
- Temporary structures such as `int8x16x2_t __temp` in `vtbx4_s8` and analogous unsigned/polynomial variants are automatic locals used only to marshal table operands.

## Dependencies

This chunk depends on earlier header definitions for NEON vector/scalar typedefs (`int8x8_t`, `float16x8_t`, `poly64x2_t`, structure-of-vector types, etc.), internal scalar/vector builtin pointer typedefs (`__builtin_aarch64_simd_qi`, `__builtin_aarch64_simd_hi`, `__builtin_aarch64_simd_sf`, and related forms), constants such as `__AARCH64_INT64_C`, and helper intrinsics/macros including `vget_lane_f64`, `vset_lane_f64`, `vdup_n_f16`, `vdupq_n_f16`, `vmov_n_u8`, `vreinterpret_u8_s8`, `vcombine_*`, `vtbl*`, `vbsl*`, and `__aarch64_vget_lane_any`.

It also depends on GCC's AArch64 builtin namespace: many wrappers are only thin type-appropriate aliases over `__builtin_aarch64_*` functions, with suffixes encoding vector mode and signedness. Correctness relies on those builtins enforcing lane-immediate ranges, shift-immediate ranges, target feature availability, and signed/unsigned semantics.

## Risks And Edge Cases

- The chunk starts and ends mid-sequence. Any per-file reconstruction must include the missing return type for `vnegq_s32` before line 17397 and the rest of the FP16 two-operand block after line 25981.
- Immediate operands (`const int` lanes and shifts) are passed directly to builtins. Invalid or non-constant values should be diagnosed by builtin constraints elsewhere; this chunk does not validate them.
- Endian-specific `__builtin_shuffle` masks are numerous and hand-written. A mask typo would silently change lane ordering for only big-endian or only little-endian AArch64.
- Store wrappers use pointer casts to GCC internal vector pointer types. These are intentional for builtin lowering but are sensitive to aliasing, alignment expectations, and ABI representation of public NEON typedefs.
- Several signed-to-unsigned wrappers cast operands to signed vector types before calling a builtin, relying on bit-preserving reinterpretation rather than value conversion. This is common in this header but easy to misread during refactoring.
- Scalar or one-lane vector wrappers implemented through `__a[0]`, `vget_lane_f64`, or `vset_lane_f64` must preserve the same semantics as the corresponding vector builtins, including FP exception/rounding behavior for scalar math builtins.
- The SHA and FP16 blocks alter target options locally. Missing `pop_options` in later chunks, or accidental movement of definitions across those pragmas, would expose APIs under the wrong target feature set.

## Unresolved Cross-Chunk References

- `vnegq_s32` begins before this chunk; line 17397 is its attribute line, not the function's return type.
- The FP16 target-options block that starts at lines 25494-25495 continues past line 25981. The matching `#pragma GCC pop_options` and subsequent FP16 two-operand APIs are outside this chunk.
- Helper APIs and typedefs referenced here are defined outside this chunk, especially lane access helpers, vector combine/reinterpret helpers, table lookup helpers, bit-select helpers, and all public NEON type aliases.
- The builtin declarations and target-specific semantics live in GCC internals outside `arm_neon.h`; this chunk only exposes inline wrappers around them.
