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
