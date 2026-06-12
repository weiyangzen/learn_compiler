# Research: sources/gcc/gcc/config/arm/arm_neon.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8a3ef86c13ad_0001: lines 1-8573
- chunk_f5e9ab47688a_0002: lines 8574-16235
- chunk_62e7a69b0444_0003: lines 16236-21504

## Synthesized Findings

### chunk_8a3ef86c13ad_0001 lines 1-8573

# Chunk Research: chunk_8a3ef86c13ad_0001

Source path: `sources/gcc/gcc/config/arm/arm_neon.h`
Line range: 1-8573

## Overview

This chunk is the opening 8573 lines of GCC's public ARM NEON intrinsics header. It establishes the header guard, ABI and target feature gating, the user-visible NEON vector/scalar typedefs, aggregate tuple structs, lane-index normalization helpers, and the first 1113 always-inline intrinsic wrappers.

The chunk covers these major API regions:

- Lines 1-57: license, `_GCC_ARM_NEON_H`, soft-float ABI rejection, `fpu=neon` target push, C++ `extern "C"`, and includes for `arm_fp16.h`, `arm_bf16.h`, and `stdint.h`.
- Lines 59-69: endian-sensitive lane-index macros `__arm_lane` and `__arm_laneq`.
- Lines 71-124: scalar and vector typedefs for signed, unsigned, floating, bfloat16, and polynomial NEON types.
- Lines 126-540: tuple structs such as `int8x8x2_t`, `uint32x4x3_t`, `float32x4x4_t`, and crypto-gated `poly64*` tuple variants.
- Lines 542-2370: add, multiply, multiply-accumulate, rounding, subtract, saturating, widening, narrowing, and rounded high-half arithmetic families.
- Lines 2374-3443: comparison, absolute value, test, absolute difference, and absolute accumulate families.
- Lines 3449-4014: min/max, NaN-number min/max, pairwise add/min/max, pairwise widening accumulate, reciprocal step, and reciprocal-square-root step.
- Lines 4021-5762: variable shifts, rounding/saturating shifts, immediate shifts, shift-accumulate, shift insert left/right, and crypto-gated `poly64` shift insert wrappers.
- Lines 5768-6181: negation, saturating negation, bitwise not, count-leading-sign/zero, population count, reciprocal estimate, and reciprocal-square-root estimate.
- Lines 6188-7466: lane extract/set, vector creation, duplication/move aliases, lane duplication, combine, high/low half extraction, with special FP16 macros and crypto-gated `poly64` wrappers.
- Lines 7472-7745: float/integer conversion, FP16 conversion under `fpu=neon-fp16`, fixed-point conversion, narrowing/saturating moves, signed-to-unsigned saturating moves, and widening moves.
- Lines 7752-7930: table lookup/extension wrappers for `vtbl*` and `vtbx*`.
- Lines 7938-8573: lane and scalar-by-vector multiply/multiply-accumulate families; the chunk ends at the body of `vmla_n_s32`.

## APIs And Data Contracts

The file is a C/C++ header API. Its exported contract is the ARM NEON intrinsic namespace: vector typedefs, tuple structs, and functions/macros named with the standard NEON prefixes (`vadd`, `vsub`, `vmul`, `vmla`, `vq*`, `vc*`, `vsh*`, `vget_lane`, `vset_lane`, `vdup`, `vcombine`, `vtbl`, etc.).

Core type contracts in this chunk:

- 64-bit vectors include `int8x8_t`, `int16x4_t`, `int32x2_t`, `int64x1_t`, `uint8x8_t`, `uint16x4_t`, `uint32x2_t`, `uint64x1_t`, `float32x2_t`, `poly8x8_t`, `poly16x4_t`, and conditionally `float16x4_t`.
- 128-bit vectors include `int8x16_t`, `int16x8_t`, `int32x4_t`, `int64x2_t`, `uint8x16_t`, `uint16x8_t`, `uint32x4_t`, `uint64x2_t`, `float32x4_t`, `poly8x16_t`, `poly16x8_t`, and conditionally `float16x8_t`.
- `bfloat16x4_t` and `bfloat16x8_t` are typedefed early, but most BF16 operations are outside this chunk.
- `poly64_t`, `poly128_t`, `poly64x1_t`, and `poly64x2_t` are only introduced inside temporary `fpu=crypto-neon-fp-armv8` target pragmas.
- Tuple structs have a single public member `val[N]`, where `N` is 2, 3, or 4, and are used by table lookup wrappers and later load/store interleave APIs.

Function wrapper contracts:

- Every inline wrapper uses `__extension__ extern __inline` plus `__always_inline__`, `__gnu_inline__`, and `__artificial__`, so users see intrinsic-like calls but GCC lowers them as builtins or vector operations.
- Simple arithmetic and comparisons often use GCC vector operators directly (`+`, `-`, `*`, comparisons, bit operations).
- Operations needing exact NEON instruction selection use `__builtin_neon_*` calls and cast unsigned or polynomial operands through signed builtin vector types when required by backend builtin signatures.
- Immediate and lane forms expose `const int` parameters. Correctness depends on GCC builtin range checking or explicit `__builtin_arm_lane_check` in FP16 statement-expression macros.
- FP16 lane get/set cannot be normal functions because `__fp16` is not accepted as a normal function argument/return type in this context; `vget_lane_f16`, `vgetq_lane_f16`, `vset_lane_f16`, and `vsetq_lane_f16` are macros that evaluate into statement expressions.
- `vmov_n_*` wrappers are aliases implemented by calling corresponding `vdup_n_*` wrappers.

## Control Flow

There is no runtime control flow beyond straight-line inline expressions. The control flow that matters is preprocessor and target-feature selection:

1. The header probes whether forcing `fpu=vfp` defines `__ARM_FP`. If not, it defines `__ARM_SOFT_ABI` and emits a hard error because NEON intrinsics are unavailable with the soft-float ABI.
2. For supported ABIs, it pushes `fpu=neon` for the main body and opens `extern "C"` under C++.
3. `__ARM_BIG_ENDIAN` changes lane indexing through `__arm_lane` and `__arm_laneq`, reversing indices within architectural 64-bit halves.
4. FP16 typedefs and wrappers are compiled only when `__ARM_FP16_FORMAT_IEEE` or `__ARM_FP16_FORMAT_ALTERNATIVE` is present.
5. Crypto polynomial 64/128 types and selected `poly64` APIs are enclosed in `#pragma GCC target ("fpu=crypto-neon-fp-armv8")` islands.
6. VFPv4 fused multiply-add/subtract wrappers are enclosed in `fpu=neon-vfpv4` target pragmas.
7. ARMv8 rounding wrappers (`vrnd*`) are guarded by `#if __ARM_ARCH >= 8`.
8. `__ARM_FEATURE_QRDMX` gates the rounded doubling multiply-accumulate/subtract families, including vector, lane, and scalar-by-vector forms visible here.
9. `__FAST_MATH__` changes some float wrappers from builtin calls to direct vector operators, mostly for add/sub/mul/equality and absolute comparisons.

Within each intrinsic body, unsigned and polynomial wrappers frequently cast to signed builtin-compatible vector types before calling a backend builtin, then cast back to the public return type.

## State

This header maintains compile-time state, not runtime state:

- Include state is guarded by `_GCC_ARM_NEON_H`.
- Target-option state is pushed and popped repeatedly around feature-specific sections. The outer body remains under `fpu=neon`; local islands temporarily enable VFPv4, ARMv8 FP, crypto polynomial support, or FP16 conversion support.
- Endianness state is encoded in `__arm_lane` and `__arm_laneq`, affecting lane-addressing macros and direct vector index expressions.
- Type state is established by typedefs and tuple structs before any wrapper references them.
- Builtin lowering state is implicit in GCC's ARM backend builtin namespace (`__builtin_neon_*`, `__builtin_arm_lane_check`) and internal vector scalar typedefs such as `__builtin_neon_qi`, `__builtin_neon_hi`, `__builtin_neon_si`, and `__builtin_neon_sf`.

No global variables or mutable storage are introduced. Table lookup wrappers use local unions to reinterpret tuple structs as backend aggregate types (`__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`) before calling `vtbl`/`vtbx` builtins.

## Dependencies

Visible dependencies in this chunk:

- GCC ARM target pragmas: `#pragma GCC push_options`, `#pragma GCC pop_options`, and `#pragma GCC target`.
- GCC vector extensions and machine-provided SIMD typedefs including `__simd64_*`, `__simd128_*`, `__builtin_neon_*` vector/scalar types, and vector operators.
- GCC ARM/NEON builtins such as `__builtin_neon_vaddlsv8qi`, `__builtin_neon_vqdmulh_nv4hi`, `__builtin_neon_vget_lanev8qi`, and `__builtin_arm_lane_check`.
- Target predefines: `__ARM_FP`, `__ARM_SOFT_ABI`, `__ARM_BIG_ENDIAN`, `__ARM_ARCH`, `__ARM_FEATURE_QRDMX`, `__ARM_FP16_FORMAT_IEEE`, `__ARM_FP16_FORMAT_ALTERNATIVE`, and `__FAST_MATH__`.
- Included headers: `arm_fp16.h` for FP16 scalar support, `arm_bf16.h` for BF16 typedef support, and `stdint.h` for fixed-width scalar lane types.
- Backend support for feature-specific target names: `fpu=vfp`, `fpu=neon`, `fpu=crypto-neon-fp-armv8`, `fpu=neon-vfpv4`, `fpu=neon-fp-armv8`, and `fpu=neon-fp16`.

## Risks

- This is a public ABI/API header. Changes to typedef names, tuple struct layout, function names, or gating conditions can break user code and GCC tests.
- Lane indexing is sensitive on big-endian targets. Wrappers/macros that index vectors directly must use `__arm_lane`/`__arm_laneq` consistently, while builtin lane operands may use architectural lane numbering directly.
- FP16 get/set are macros with statement expressions, not functions. They evaluate operands into temporaries, but they still differ from function wrappers in diagnostics, addressability, and macro expansion behavior.
- `__FAST_MATH__` selects direct vector operators for some float wrappers. That can change NaN/signaling/exception behavior relative to builtin lowering, so any edits must preserve the intended strict-vs-fast split.
- Unsigned and polynomial wrappers often rely on signed reinterpret casts to match builtin signatures. A type-width or cast mismatch would compile but generate incorrect lane semantics.
- Target pragma islands must be balanced exactly. Missing or misplaced `pop_options` would leak feature requirements into later APIs or hide intrinsics under the wrong target.
- Immediate shift and lane arguments rely on backend builtin constraints. If wrappers are rewritten through ordinary C expressions, compile-time range diagnostics and instruction selection may regress.
- The file appears generated or generator-like; manual edits risk desynchronizing systematic families across vector widths, signedness variants, and q/non-q forms.
- This chunk stops mid-family at `vmla_n_s32`; a report based only on this range must not claim complete coverage of scalar-by-vector multiply-accumulate/subtract APIs.

## Unresolved Cross-Chunk References

- The scalar-by-vector `_n` family continues after line 8573. At this boundary, `vmla_n_s32` is the last visible wrapper and related unsigned, q, long, saturating, and subtract forms are expected later.
- Later chunks likely contain load/store, reinterpret, transpose/zip/unzip, extract/insert, cryptographic, FP16 arithmetic, dot-product, BF16, and newer architecture-extension wrappers. This chunk only establishes some prerequisite types and early arithmetic/manipulation APIs for them.
- `bfloat16x4_t` and `bfloat16x8_t` are typedefed here, but BF16 tuple structs and operational wrappers are outside this range.
- The outer `extern "C"`, `#pragma GCC pop_options`, ABI `#endif`, and final include guard close are outside this chunk.
- Any merged per-file report should reconcile duplicate or alias API families such as `vdup_n_*` versus `vmov_n_*`, and feature-gated families split across target pragma islands.


### chunk_f5e9ab47688a_0002 lines 8574-16235

# Chunk Research: chunk_f5e9ab47688a_0002

Source path: `sources/gcc/gcc/config/arm/arm_neon.h`
Line range: 8574-16235

## Overview

This chunk covers a large middle section of GCC's ARM NEON intrinsic header. It is almost entirely generated-style `__extension__ extern __inline` wrapper code mapping public ARM NEON intrinsic names onto GCC vector operations, `__builtin_neon_*` compiler builtins, or plain C vector casts/operators.

The requested range starts at line 8574 with the closing brace of `vmla_n_s32()` from the preceding chunk, then defines 881 inline wrappers through `vreinterpret_s64_u64()`. The final line, 16235, begins the next wrapper declaration, `vreinterpret_s64_s8()`, whose signature/body are outside this chunk.

Major API families in this slice include scalar multiply-accumulate/subtract intrinsics, vector extract/reverse/select/shuffle intrinsics, structure load/store intrinsics for one to four vectors, bitwise vector operators, and the beginning of the reinterpret-cast matrix.

## APIs

- Scalar lane-style arithmetic wrappers: `vmla_n_*`, `vmlaq_n_*`, `vmlal_n_*`, `vqdmlal_n_*`, `vmls_n_*`, `vmlsq_n_*`, `vmlsl_n_*`, and `vqdmlsl_n_*` for signed, unsigned, and float vector forms. These return the corresponding vector type and call builtins such as `__builtin_neon_vmla_n*`, `__builtin_neon_vmlal*_n*`, `__builtin_neon_vmls_n*`, and saturating doubling variants.
- Extract wrappers: `vext_*` and `vextq_*` for signed, unsigned, float, and polynomial vectors. They pass two vectors and a constant lane offset to `__builtin_neon_vext*` builtins. `poly64` variants are gated with `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`.
- Reverse wrappers: `vrev64*`, `vrev32*`, and `vrev16*` use `__builtin_shuffle` with constant masks to reverse elements within 64-bit, 32-bit, or 16-bit groups for supported signed, unsigned, float, and polynomial element widths.
- Bitwise select wrappers: `vbsl_*` and `vbslq_*` take an unsigned mask vector and two payload vectors, cast to the builtin operand shape, and call `__builtin_neon_vbsl*`. `poly64` forms are crypto-target scoped.
- Transpose/interleave/deinterleave wrappers: `vtrn*`, `vzip*`, and `vuzp*` return `x2` aggregate vector structs. Each creates a local `__rv`, fills `__rv.val[0]` and `__rv.val[1]` with `__builtin_shuffle`, and returns it. These contain explicit `__ARM_BIG_ENDIAN` alternate masks.
- Single-structure loads and stores: `vld1*`, `vld1q*`, `vst1*`, and `vst1q*` cover scalar pointer loads/stores, `_x2`, `_x3`, `_x4` structure forms, lane forms, and duplicate-load forms. Aggregate structure forms bridge through unions whose `__i` member is a public NEON aggregate type and whose `__o` member is an internal aggregate machine mode such as `__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`, or `__builtin_neon_xi`.
- Multi-structure loads and stores: `vld2*`, `vld3*`, `vld4*`, `vst2*`, `vst3*`, and `vst4*` plus selected `q`, lane, and duplicate variants call `__builtin_neon_vld[234]*` or `__builtin_neon_vst[234]*` builtins. Poly64 variants are again scoped with the crypto target pragma.
- Direct bitwise operators: `vand*`, `vorr*`, `veor*`, `vbic*`, and `vorn*` use GCC vector operators directly: `&`, `|`, `^`, `& ~`, and `| ~`. They cover signed and unsigned integer vectors in 64-bit and 128-bit shapes.
- Reinterpret wrappers: the chunk begins the `vreinterpret_*_*` cast matrix for 64-bit vector widths. It includes conversions among `poly8x8_t`, `poly16x4_t`, `float16x4_t`, `float32x2_t`, `poly64x1_t`, and `int64x1_t`/`uint64x1_t` through simple C casts. FP16 entries are conditionally compiled under `__ARM_FP16_FORMAT_IEEE || __ARM_FP16_FORMAT_ALTERNATIVE`; `poly64` entries use crypto-target pragmas.

## Control Flow

Most functions are straight-line one-return wrappers: cast operands to the builtin's expected vector or scalar mode, call the builtin, cast the result back to the public NEON type, and return. Direct bitwise wrappers skip builtins entirely and return the vector expression result.

The main nontrivial control flow is in the `vtrn`, `vzip`, and `vuzp` families. Each wrapper allocates an aggregate return object, then uses `#ifdef __ARM_BIG_ENDIAN` to choose masks appropriate to GCC vector extension indexing on big-endian targets. The false branch uses little-endian masks. Both branches assign the two aggregate fields and then return the populated struct.

Load/store aggregate wrappers use a repeated union conversion pattern. Loads declare a return union, call the builtin into the internal aggregate member, then return the public aggregate member. Lane loads use one union to convert the existing aggregate input to an internal aggregate and another for the return. Stores convert the public aggregate input through a union and pass the internal member to the builtin.

Preprocessor flow also controls API visibility. FP16 wrappers only exist when an ARM half-precision format macro is set. Poly64 and several 64-bit polynomial reinterpret/load/store/select/extract forms are wrapped in `#pragma GCC push_options`, `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`, and `#pragma GCC pop_options`, making those inline bodies target-feature specific.

## State

There is no persistent runtime state in this chunk. Every wrapper is an inline function with only parameters and local temporaries.

Local state is limited to:

- `__rv` aggregate return variables in `vtrn`, `vzip`, and `vuzp`.
- Union locals named `__rv` and `__bu` used to bridge between public vector-aggregate structs and GCC internal aggregate vector modes.
- Pointer parameters for loads/stores, which are cast to builtin scalar mode pointers such as `const __builtin_neon_qi *`, `__builtin_neon_hi *`, or `__builtin_neon_sf *`.
- Immediate lane or offset parameters named `__c`; these are declared `const int` but their legal ranges are enforced by the corresponding builtin/intrinsic semantics, not by explicit checks in the wrapper bodies.

## Dependencies

- Public NEON scalar, vector, and aggregate typedefs must be defined earlier in `arm_neon.h`, including `int8x8_t`, `uint8x16_t`, `poly64x1_t`, `float16x8x4_t`, and the `x2`/`x3`/`x4` aggregate structures with `.val[]` fields.
- GCC internal vector scalar/machine-mode typedefs are required: `__builtin_neon_qi`, `__builtin_neon_hi`, `__builtin_neon_si`, `__builtin_neon_di`, `__builtin_neon_sf`, and aggregate modes including `__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`, and `__builtin_neon_xi`.
- Arithmetic, extract, select, and memory wrappers depend on GCC builtins named by operation and vector mode, including `__builtin_neon_vmla_n*`, `__builtin_neon_vmls_n*`, `__builtin_neon_vext*`, `__builtin_neon_vbsl*`, `__builtin_neon_vld1*`, `__builtin_neon_vld2*`, `__builtin_neon_vld3*`, `__builtin_neon_vld4*`, and matching `vst*` builtins.
- Shuffle-based wrappers depend on GCC's `__builtin_shuffle` semantics and vector-literal masks of matching unsigned element type.
- Target gating depends on preprocessor macros and pragmas: `__ARM_BIG_ENDIAN`, `__ARM_FP16_FORMAT_IEEE`, `__ARM_FP16_FORMAT_ALTERNATIVE`, and `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`.
- Correct code generation depends on GCC vector extension support for direct vector bitwise operators and vector casts between same-sized NEON public types.

## Risks

- The chunk boundaries split functions: line 8574 only closes `vmla_n_s32()` from the previous chunk, and line 16235 starts `vreinterpret_s64_s8()` without including its signature continuation or body.
- The wrappers contain no runtime validation for immediate lane or offset arguments. Invalid `__c` values rely on builtin constraints and compiler diagnostics; edits that hide constants from the compiler could weaken diagnostics or produce invalid builtin calls.
- `__ARM_BIG_ENDIAN` shuffle masks are hand-encoded throughout the `vtrn`, `vzip`, and `vuzp` families. Any change must preserve both GCC vector indexing rules and ARM intrinsic lane ordering.
- Load/store wrappers cast user pointers to internal builtin scalar pointer types. This is normal for this header but sensitive to alignment, aliasing assumptions, volatile absence, and exact element-width matching.
- Aggregate load/store wrappers rely on union layout compatibility between public NEON aggregate structs and internal builtin aggregate modes. A typedef or ABI layout change outside this chunk can silently invalidate these bridges.
- FP16 APIs are conditional. Code that assumes `vld*_f16`, `vst*_f16`, or `vreinterpret_*_f16` always exist will fail on targets without either FP16 format macro.
- Poly64 APIs are scoped with crypto NEON target pragmas. Moving functions across pragma boundaries or dropping a `pop_options` would leak target options to unrelated wrappers or make poly64 wrappers unavailable/miscompiled.
- Direct bitwise wrappers use signed vector types as operands for bitwise operators. This depends on GCC vector extension behavior and should not be refactored into scalar loops or arithmetic forms without preserving bit-exact semantics.
- Reinterpret wrappers are pure casts, not conversions. Their API contract is bit reinterpretation; replacing them with numeric conversions would be a behavioral bug.

## Unresolved Cross-Chunk References

- The signature and first part of `vmla_n_s32()` precede line 8574, while this chunk contains only its closing brace.
- `vreinterpret_s64_s8()` begins at line 16235 and continues after this chunk; later `vreinterpret_s64_*` and additional reinterpret families are outside the requested range.
- Type definitions for all NEON public vector and aggregate types, internal `__builtin_neon_*` mode typedefs, and feature macros are defined earlier in the file or by GCC target headers.
- The compiler builtin implementations and their lane-range/type constraints are outside this header, in GCC's ARM NEON builtin machinery.
- This chunk shows many conditional FP16 and crypto-poly64 wrappers, but the higher-level feature selection logic that defines the controlling macros is outside the range.


### chunk_62e7a69b0444_0003 lines 16236-21504

# Chunk Research: chunk_62e7a69b0444_0003

Source path: `sources/gcc/gcc/config/arm/arm_neon.h`
Line range: 16236-21504

## Scope

This chunk is the final contiguous slice of GCC's ARM NEON public intrinsic header. It starts in the middle of the scalar-width `vreinterpret_*` wrapper table and runs through the end of the header guard. The visible code is almost entirely `__extension__ extern __inline` functions with `__always_inline__`, `__gnu_inline__`, and `__artificial__` attributes. These wrappers expose ARM Advanced SIMD, crypto, FP16, dot-product, complex-number, I8MM, and BF16 intrinsics to C/C++ users by mapping stable ACLE-style names to GCC vector casts, `__builtin_neon_*` builtins, `__builtin_arm_crypto_*` builtins, target-specific pragma regions, and a few handwritten shuffles or helper compositions.

The chunk can be divided into these major regions:

- Lines 16236-18272 finish the reinterpret-cast intrinsic matrix for 64-bit and 128-bit vector types, including signed, unsigned, floating, polynomial, FP16, BF16, `poly64`, and `poly128` combinations. Most functions are pure C vector casts.
- Lines 18276-18496 are under `#pragma GCC target ("fpu=crypto-neon-fp-armv8")` and define `poly128` load/store helpers, `poly64` equality/test emulation, AES, SHA1, SHA256, and polynomial multiply wrappers.
- Lines 18500-19353 define FP16 arithmetic intrinsics under `#pragma GCC target ("fpu=neon-fp-armv8")` and `#if defined (__ARM_FEATURE_FP16_VECTOR_ARITHMETIC)`.
- Lines 19356-19545 define half-precision data-processing helpers under the FP16 format macros.
- Lines 19549-19642 define ARMv8.2 dot-product wrappers under `#if __ARM_ARCH >= 8` and `#pragma GCC target ("arch=armv8.2-a+dotprod")`.
- Lines 19644-19846 define FP16 fused multiply-add/subtract long wrappers under `arch=armv8.2-a+fp16fml`.
- Lines 19848-20371 define ARMv8.3 complex-number intrinsics and mixed signed/unsigned dot-product lane forms. The whole region is gated by `#if __ARM_ARCH >= 8` with an inner `arch=armv8.3-a` target, plus `+fp16` for FP16 complex forms and `arch=armv8.2-a+i8mm` for the `vusdot`/`vsudot` lane forms.
- Lines 20373-20399 define 8-bit integer matrix multiply wrappers under `arch=armv8.2-a+i8mm`.
- Lines 20401-21492 define BF16 scalar/vector construction, lane access macros, reinterpret wrappers, dot/conversion/matrix/fused operations, load/store structs, and lane load/store wrappers under `arch=armv8.2-a+bf16`.
- Lines 21494-21504 close the C++ linkage block, pragma state, `__ARM_SOFT_ABI`, and the header guard.

## APIs

All visible callable APIs are header-only inline intrinsics. They do not own out-of-line definitions; their ABI is the function signature and the lowered GCC builtin or vector operation.

The reinterpret APIs include scalar 64-bit and vector 128-bit forms:

- Scalar-width forms visible at the start include `vreinterpret_s64_*`, `vreinterpret_u64_*`, `vreinterpret_s8_*`, `vreinterpret_s16_*`, `vreinterpret_s32_*`, `vreinterpret_u8_*`, `vreinterpret_u16_*`, and `vreinterpret_u32_*` over 64-bit NEON vector storage.
- Vector-width forms include `vreinterpretq_p8_*`, `vreinterpretq_p16_*`, `vreinterpretq_f16_*`, `vreinterpretq_f32_*`, `vreinterpretq_p64_*`, `vreinterpretq_p128_*`, `vreinterpretq_s64_*`, `vreinterpretq_u64_*`, `vreinterpretq_s8_*`, `vreinterpretq_s16_*`, `vreinterpretq_s32_*`, `vreinterpretq_u8_*`, `vreinterpretq_u16_*`, and `vreinterpretq_u32_*`.
- Crypto-polynomial reinterpret functions involving `poly64x1_t`, `poly64x2_t`, and `poly128_t` are wrapped in `fpu=crypto-neon-fp-armv8` pragma regions. FP16 variants are further gated by `__ARM_FP16_FORMAT_IEEE` or `__ARM_FP16_FORMAT_ALTERNATIVE`.
- BF16 reinterpret coverage is added later for `bfloat16x4_t` and `bfloat16x8_t` to and from integer, floating, and polynomial vector types.

The crypto and polynomial APIs expose:

- `vldrq_p128` and `vstrq_p128` for loading/storing `poly128_t`, with explicit big-endian lane swapping.
- `vceq_p64`, `vceqz_p64`, `vceqq_p64`, `vceqzq_p64`, and `vtst_p64`. These are not direct single-instruction wrappers; they emulate missing `poly64` comparisons/tests through reinterpretation to `uint32`, per-half operations, and pairwise reductions.
- AES wrappers `vaeseq_u8`, `vaesdq_u8`, `vaesmcq_u8`, and `vaesimcq_u8`.
- SHA wrappers `vsha1h_u32`, `vsha1cq_u32`, `vsha1pq_u32`, `vsha1mq_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`, `vsha256hq_u32`, `vsha256h2q_u32`, `vsha256su0q_u32`, and `vsha256su1q_u32`.
- Polynomial multiply wrappers `vmull_p64` and `vmull_high_p64`, both lowering to `__builtin_arm_crypto_vmullp64` after extracting/casting lanes.

The FP16 arithmetic APIs cover absolute difference, absolute value, add/subtract, comparisons, integer conversion, rounding-mode conversion, FMA/FMS, min/max and minnm/maxnm, multiply, negation, pairwise add/min/max, reciprocal and reciprocal-square-root estimate/step, and rounding: `vabd*_f16`, `vabs*_f16`, `vadd*_f16`, `vcage*`, `vcagt*`, `vcale*`, `vcalt*`, `vceq*`, `vcge*`, `vcgt*`, `vcle*`, `vclt*`, `vcvt*`, `vfma*`, `vfms*`, `vmax*`, `vmin*`, `vmul*`, `vneg*`, `vpadd_f16`, `vpmax_f16`, `vpmin_f16`, `vrecpe*`, `vrecps*`, `vrnd*`, `vrsqrte*`, `vrsqrts*`, and `vsub*`. Some arithmetic and comparison functions use direct vector operators when `__FAST_MATH__` is defined and builtins otherwise.

The half-precision data-processing APIs include `vbsl*_f16`, duplication and move aliases (`vdup*_f16`, `vmov*_f16`), extraction/extension (`vext*_f16`), reversal (`vrev64*_f16`), and structured shuffles (`vtrn*_f16`, `vuzp*_f16`, `vzip*_f16`). The structured shuffles return `float16x4x2_t` or `float16x8x2_t` structs and have separate `__ARM_BIG_ENDIAN` shuffle masks.

The dot-product and matrix APIs include unsigned/signed dot products (`vdot_*`, `vdotq_*`, lane and laneq forms), mixed signed/unsigned dot products (`vusdot*`, `vsudot*`), and I8MM matrix multiply accumulate wrappers (`vmmlaq_s32`, `vmmlaq_u32`, `vusmmlaq_s32`). These lower to `udot`, `sdot`, `usdot`, `sudot`, `smmla`, `ummla`, and `usmmla` builtins.

The FP16 FML APIs include low/high long multiply-add and multiply-subtract variants from half to single precision: `vfmlal_*`, `vfmlsl_*`, `vfmlalq_*`, and `vfmlslq_*`, with scalar lane, vector lane, and laneq forms. Lane variants explicitly call `__builtin_arm_lane_check` before lowering to the builtin.

The complex-number APIs include FP16 and FP32 complex add and complex multiply-accumulate with rotations 0, 90, 180, and 270 degrees, plus lane/laneq variants: `vcadd_rot*`, `vcmla*`, and `vcmlaq*` families. The `rot270` add wrappers visibly lower to the same `vcadd90` builtin name as the `rot90` wrappers, which may reflect the backend builtin convention but is a cross-check point for the merged report.

The BF16 APIs include:

- Construction and lane helpers: `vcreate_bf16`, `vdup_n_bf16`, `vdupq_n_bf16`, `vdup_lane_bf16`, `vdupq_lane_bf16`, macros `vset_lane_bf16`, `vsetq_lane_bf16`, `vget_lane_bf16`, `vgetq_lane_bf16`, `vdup_laneq_bf16`, `vdupq_laneq_bf16`, `vduph_lane_bf16`, `vduph_laneq_bf16`, `vget_high_bf16`, `vget_low_bf16`, and `vcombine_bf16`.
- Reinterpret wrappers between BF16 vectors and integer, float32, polynomial, FP16, `poly64`, and `poly128` vector types.
- BF16 arithmetic/conversion wrappers: `vbfdot*`, `vcvt_f32_bf16`, `vcvtq_low_f32_bf16`, `vcvtq_high_f32_bf16`, `vcvt_bf16_f32`, `vcvtq_low_bf16_f32`, `vcvtq_high_bf16_f32`, `vbfmmlaq_f32`, `vbfmlalbq_f32`, `vbfmlaltq_f32`, and lane/laneq fused forms.
- Aggregate typedefs `bfloat16x4x2_t`, `bfloat16x8x2_t`, `bfloat16x4x3_t`, `bfloat16x8x3_t`, `bfloat16x4x4_t`, and `bfloat16x8x4_t`.
- BF16 load/store APIs: `vst1*_bf16`, `vst2*_bf16`, `vst3*_bf16`, `vst4*_bf16`, `vld1*_bf16`, `vld2*_bf16`, `vld3*_bf16`, `vld4*_bf16`, duplicate-load forms, lane-load forms, and lane-store forms.

## Control Flow

The runtime control flow inside nearly every wrapper is a single return statement. Most wrappers either cast a vector value to another vector type, invoke a single GCC builtin, or call a short existing helper such as `vdup_n_f16`, `vgetq_lane_bf16`, `vget_high_p64`, or `vcombine_u64`.

The visible conditional flow is mostly compile-time:

- `#if defined (__ARM_FP16_FORMAT_IEEE) || defined (__ARM_FP16_FORMAT_ALTERNATIVE)` controls exposure of FP16-typed reinterpret and data-processing APIs.
- `#if defined (__ARM_FEATURE_FP16_VECTOR_ARITHMETIC)` controls the FP16 arithmetic block under `fpu=neon-fp-armv8`.
- `#if __ARM_ARCH >= 8` controls dot-product and complex-number extension blocks.
- `#ifdef __FAST_MATH__` chooses direct vector operators for selected FP16 add, subtract, multiply, and comparison operations; otherwise the wrappers use specific builtins.
- `#ifdef __ARM_BIG_ENDIAN` selects alternate lane order for `vldrq_p128`, `vstrq_p128`, and FP16 shuffle helpers.
- Repeated `#pragma GCC push_options`, `#pragma GCC target (...)`, and `#pragma GCC pop_options` brackets temporarily enable instruction-set features for declarations in that region without permanently changing the surrounding header target state.

The few nontrivial runtime flows are local and deterministic:

- `vldrq_p128` on big-endian targets loads two `poly64_t` halves with `vld1_p64`, swaps them through `vcombine_p64`, and reinterprets the result to `poly128_t`; little-endian targets use `vld1q_p64` directly.
- `vstrq_p128` reverses that big-endian mapping by reinterpreting to `poly64x2_t`, extracting high/low halves, recombining them in storage order, and calling `vst1q_p64`.
- `vceq_p64` reinterprets two `poly64x1_t` values to `uint32x2_t`, compares 32-bit halves, reduces the pair with `vpmin_u32`, and reinterprets the single-lane result to `uint64x1_t`. `vceqq_p64` applies `vceq_p64` separately to high and low lanes and combines results.
- `vtst_p64` is analogous to `vceq_p64` but uses `vtst_u32` and `vpmax_u32` so any matching tested bit across the two halves produces an all-ones 64-bit result.
- BF16 aggregate load/store wrappers use local anonymous unions to convert between public aggregate structs and GCC internal vector tuple types such as `__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`, `__builtin_neon_ci`, and `__builtin_neon_xi`.
- BF16 lane macros evaluate input expression arguments into temporaries, call `__builtin_arm_lane_check`, access the architecture-adjusted index through `__arm_lane` or `__arm_laneq`, and return the modified vector or extracted scalar from a GNU statement expression.

## State And Invariants

There is no persistent mutable state. The chunk's state is compile-time state: target feature options, macro guards, vector type definitions established earlier in the file, and emitted inline intrinsic definitions.

Important invariants visible in this chunk:

- The wrapper attribute triplet is consistent for public inline functions: `__always_inline__`, `__gnu_inline__`, and `__artificial__`. This keeps the header API inlined and debug-attributed as compiler-provided code.
- Reinterpret wrappers preserve the bit pattern and vector width; they do not perform numeric conversion. Their only semantic action is a C vector cast.
- Target feature pragmas are balanced within the chunk. Crypto, FP16 arithmetic, FP16 FML, complex, I8MM, and BF16 blocks all restore previous options with `#pragma GCC pop_options`.
- Public BF16 tuple structs store only `val[N]` arrays of BF16 vectors and mirror the aggregate shapes used by other NEON tuple types elsewhere in the header.
- Lane-index APIs rely on `const int` operands and either call lane-check builtins directly or pass the index to a GCC builtin expected to enforce immediate/lane constraints. BF16 macros explicitly adjust lane numbering through `__arm_lane` and `__arm_laneq`.
- Big-endian handling is explicit only where lane order matters for memory layout or shuffle results. Pure reinterpret casts have no endian branch.
- The end of the chunk closes `extern "C"` for C++, restores an outer pragma option stack, closes an enclosing feature/header conditional, undefines `__ARM_SOFT_ABI`, and closes the file's final header guard.

## Dependencies

This chunk depends on declarations and macros from earlier chunks of the same header:

- NEON scalar/vector typedefs such as `int8x8_t`, `uint8x16_t`, `float16x4_t`, `float16x8_t`, `float32x4_t`, `poly64x2_t`, `poly128_t`, `bfloat16_t`, `bfloat16x4_t`, and `bfloat16x8_t`.
- Aggregate FP16 tuple typedefs such as `float16x4x2_t` and `float16x8x2_t`.
- Helper macros/functions such as `__arm_lane`, `__arm_laneq`, `vget_high_p64`, `vget_low_p64`, `vcombine_p64`, `vcombine_u64`, `vld1_p64`, `vld1q_p64`, `vst1q_p64`, `vdup_n_u32`, `vdupq_n_u32`, `vceq_u32`, `vtst_u32`, `vpmin_u32`, `vpmax_u32`, and multiple reinterpret helpers used by crypto emulation.
- GCC-only constructs: vector casts, vector comparison operators, compound vector literals, `__builtin_shuffle`, GNU statement expressions, anonymous unions, `__extension__`, and target option pragmas.
- ARM backend builtin names in the `__builtin_arm_crypto_*`, `__builtin_neon_*`, and `__builtin_arm_lane_check` families. Correctness depends on those builtins accepting the exact public vector types or internal tuple types used here.
- Architecture feature macros from the compiler configuration, especially `__ARM_FP16_FORMAT_IEEE`, `__ARM_FP16_FORMAT_ALTERNATIVE`, `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC`, `__ARM_ARCH`, `__ARM_BIG_ENDIAN`, and `__FAST_MATH__`.

## Risks And Edge Cases

Because this is a public compiler header, the main risks are ABI/API exposure mismatches rather than local algorithmic bugs. A missing or wrongly gated wrapper changes which intrinsics users can compile for a target feature. A wrongly scoped pragma can expose a builtin under the wrong ISA option or leak target options to later declarations.

The line range starts mid-declaration. The preceding chunk likely contains the `__extension__ extern __inline int64x1_t` line for `vreinterpret_s64_s8`; this chunk begins at the attribute line. Any merged per-file report should not treat line 16236 as the beginning of a logical API family.

The reinterpret matrix is repetitive and error-prone. Risks include missing symmetric source/target combinations, using a wrong vector width, or placing `poly64`/`poly128` variants outside the required crypto target block. The BF16 reinterpret matrix repeats the same risk for a newer type family.

Endian-specific code is concentrated in `vldrq_p128`, `vstrq_p128`, and FP16 shuffle tuple helpers. Incorrect lane masks or high/low ordering would compile cleanly but produce reversed tuple elements or different memory layout on big-endian ARM targets.

The emulated `vceq_p64` and `vtst_p64` algorithms depend on the pairwise min/max reduction semantics and on all-ones/all-zero comparison masks. These helpers should stay synchronized with comments and tests because they intentionally do not map to one direct instruction.

`__FAST_MATH__` changes selected FP16 wrappers from exact builtins to vector operators. That can affect NaN, signed zero, and exception behavior compared with strict floating-point lowering. This is deliberate but should be called out in any behavioral summary of FP16 intrinsics.

Lane indices are immediate-like parameters. Some wrappers perform visible `__builtin_arm_lane_check`, but many lane wrappers pass `__index` directly to builtins. Any consumer or refactor must preserve compile-time lane validation, range, and endian-adjusted lane numbering for BF16 macros.

The complex add `rot270` wrappers visibly call `vcadd90` builtins for both FP16 and FP32 forms. This may be the intended builtin naming convention, but it is unusual enough to require verification against backend builtin semantics before flagging as a defect.

BF16 load/store tuple wrappers rely on anonymous union punning between public structs and internal tuple vector modes. That coupling is fragile: changes to struct layout, internal tuple modes, or builtin signatures can break these wrappers while leaving simple scalar BF16 wrappers unaffected.

The final preprocessor cleanup is part of the header contract. Dropping `#undef __ARM_SOFT_ABI` or misbalancing the closing `#endif`s would leak implementation macros or break inclusion of this header in C++/C translation units.

## Unresolved Cross-Chunk References

The start of `vreinterpret_s64_s8` is outside this chunk, including its return type and `__extension__ extern __inline` declaration line. The preceding chunk must be merged to reconstruct that function exactly.

Most type definitions and helper macros used here are defined earlier in `arm_neon.h`. This chunk cannot independently explain `__arm_lane`, `__arm_laneq`, tuple structs for non-BF16 vector types, base NEON vector typedefs, or earlier reinterpret helpers.

The outer `#pragma GCC push_options`, C++ `extern "C"` opening, main header guard, and the conditional closed at line 21500 were opened before this chunk. The final report should pair these closings with their openings from earlier chunks.

The `#endif` at line 20371 closes the ARMv8 complex/dot-product region opened in this chunk, but that region also contains nested target scopes whose rationale should be reconciled with surrounding feature-gating conventions from earlier and adjacent ARM NEON header sections.

The correctness of all builtin names and target strings is ultimately tied to GCC's ARM backend definitions and tests outside this header, such as builtin registration, target feature handling, and ACLE conformance tests. This chunk exposes those dependencies but does not contain the backend implementations.

The file ends in this chunk, so there is no next chunk for this source file. Any final per-file merged report should synthesize this chunk with earlier chunks before drawing whole-header conclusions about exported intrinsic coverage.

