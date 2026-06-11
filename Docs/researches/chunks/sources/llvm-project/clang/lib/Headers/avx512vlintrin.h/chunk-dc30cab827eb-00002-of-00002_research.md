## `sources/llvm-project/clang/lib/Headers/avx512vlintrin.h`

Partial view of Clang’s AVX-512VL intrinsic header. This chunk defines many user-facing 128-bit and 256-bit AVX-512VL intrinsics as `static __inline__` functions or macros, mostly thin wrappers over Clang x86 builtins.

Purpose: expose masked, zero-masked, and unmasked forms for vector operations including shuffle, reciprocal square-root estimate, broadcast, narrowing integer conversions, extract/insert, mantissa extraction, gather, permute, align, move, and half-float conversion.

Important symbols and patterns:
- Attribute/config macros: `__DEFAULT_FN_ATTRS128`, `__DEFAULT_FN_ATTRS256`, and `_CONSTEXPR` variants decorate inline intrinsic definitions. They are undefined at the end of the header.
- Masking convention:
  - `_mask_` variants merge with old value `W`/`O`.
  - `_maskz_` variants merge with zero vectors.
  - Unmasked variants commonly pass `(__mmask8)-1`.
- Selection builtins implement merge behavior: `__builtin_ia32_selectps_*`, `selectpd_*`, `selectd_*`, `selectq_*`.
- Operation builtins include `rsqrt14*`, `pmovs*`, `pmovus*`, `pmov*`, `extract*`, `insert*`, `getmant*`, `gather3*`, `perm*`, `align*`, and `vcvtph2ps`/`vcvtps2ph`.
- Some unmasked truncating conversions use constexpr-friendly `__builtin_convertvector` and `__builtin_shufflevector` instead of instruction builtins.
- Immediate-operand intrinsics are macros, e.g. extract/insert, getmant, align, permutex, and fp16 rounding conversion.

Dependencies visible in this chunk:
- Public vector types: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__mmask8`.
- Internal vector casts: `__v4sf`, `__v8sf`, `__v2df`, `__v4df`, `__v4si`, `__v8si`, `__v2di`, `__v4di`, `__v8hi`, `__v16qi`, etc.
- Earlier intrinsic helpers are assumed available, such as `_mm_setzero_*`, `_mm256_setzero_*`, `_mm_undefined_si128`, `_mm256_shuffle_*`, `_mm*_broadcast*`, `_mm*_permutevar8x32_*`, `_mm*_move*dup_ps`.

Integration role: this is ABI-facing compiler header code. User C/C++ code including AVX-512VL intrinsics gets these names, while Clang lowers them through `__builtin_ia32_*` to target-specific IR/instructions. Correct casts and mask widths are essential because these wrappers define the source-level contract for x86 vector intrinsic APIs.

Risks and sharp edges:
- Macro intrinsics may evaluate arguments through nested macro calls; callers should avoid side-effecting expressions.
- Immediate arguments like `imm`, `C`, `B`, `I`, and `scale` are only cast here; range/constant validation is left to builtin diagnostics.
- Several narrowing conversions leave unused destination lanes undefined in unmasked forms via `_mm_undefined_si128`; consumers must not rely on padding lanes.
- Store intrinsics cast `void *` to vector element pointer types; correctness depends on builtin semantics for unaligned/masked memory behavior.
- The mixed use of instruction builtins and constexpr vector shuffles means compile-time behavior and generated instruction selection may differ by intrinsic form.

Study notes:
- Read names by pattern: source width first (`_mm` 128, `_mm256` 256), then mask mode, operation, and element type.
- For masked forms, identify the “active result” expression, then the passthrough expression selected for inactive lanes.
- The signed saturating family uses `pmovs*`; unsigned saturating uses `pmovus*`; plain truncating uses `pmov*` or `convertvector`.
- Gather wrappers encode index element width (`i32`/`i64`) and result element width/type in the builtin suffix.
