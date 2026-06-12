# Chunk Research: chunk_9c779c96ef23_0002

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-hexagon/hvx_hexagon_protos.h`
Line range: 5220-6003

## Scope

This chunk is the final slice of the checked-in LLVM Hexagon HVX intrinsic prototype header used by `stdarch-gen-hexagon`. It contains C preprocessor macro definitions for `Q6_*` HVX intrinsics and closes the enclosing `__HVX__`/header guard at lines 6001-6003. There are no C functions, structs, enums, storage definitions, or runtime initialization paths.

The range starts mid-comment for `Q6_Vsf_equals_Vw`: its `#if __HVX_ARCH__ >= 73`, assembly syntax, and C prototype begin immediately before this chunk. From line 5228 onward, each visible intrinsic is a complete repeated block: an `#if __HVX_ARCH__ >= N` guard, documentation comment with assembly/prototype/instruction metadata, a `#define Q6_*` macro, and an `#endif`.

The chunk exposes 64 `Q6_*` macros. The covered architectural groups are:

- HVX v73 floating and bfloat operations at lines 5220-5365.
- HVX v79 quantized/f8/hf operations at lines 5367-5606.
- HVX v81 qf/hf/sf operations at lines 5608-5999.
- File closure at lines 6001-6003.

## APIs And Exported Surface

The exported API surface is a set of C macro wrappers around Clang Hexagon builtins. Each macro accepts `HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`, and/or `Word32` parameters and expands to one or more `__BUILTIN_VECTOR_WRAP(__builtin_HEXAGON_V6_...)` calls.

The v73 group includes:

- `Q6_Vsf_equals_Vw` and `Q6_Vw_equals_Vsf`, integer/single-float vector conversions using `vconv_sf_w` and `vconv_w_sf`.
- `Q6_Vbf_vcvt_VsfVsf`, converting two `sf` vectors to `bf`.
- Bfloat compare-greater predicate APIs: `Q6_Q_vcmp_gt_VbfVbf`, plus accumulating `and`, `or`, and `xacc` forms.
- Bfloat min/max: `Q6_Vbf_vmax_VbfVbf`, `Q6_Vbf_vmin_VbfVbf`.
- Bfloat multiply/subtract producing `sf` vector pairs: `Q6_Wsf_vmpy_VbfVbf`, `Q6_Wsf_vmpyacc_WsfVbfVbf`, `Q6_Wsf_vsub_VbfVbf`.

The v79 group includes:

- Quantized-field extension helpers: `Q6_V_vgetqfext_VR`, `Q6_V_vgetqfextor_VVR`, `Q6_V_vsetqfext_VR`.
- f8 unary/binary operations: `Q6_V_vabs_V`, `Q6_V_vfmax_VV`, `Q6_V_vfmin_VV`, `Q6_V_vfneg_V`.
- f8/hf conversion and arithmetic: `Q6_Whf_vadd_VV`, `Q6_Vb_vcvt2_VhfVhf`, `Q6_Whf_vcvt2_Vb`, `Q6_Whf_vcvt2_Vub`, `Q6_Vub_vcvt2_VhfVhf`, `Q6_V_vcvt_VhfVhf`, `Q6_Whf_vcvt_V`, `Q6_Whf_vmpy_VV`, `Q6_Whf_vmpyacc_WhfVV`, `Q6_Whf_vsub_VV`.
- Quantized multiply by scalar register forms: `Q6_Vqf16_vmpy_VhfRhf`, `Q6_Vqf16_vmpy_Vqf16Rhf`, `Q6_Vqf32_vmpy_VsfRsf`.
- Quantized merge helper: `Q6_V_vmerge_VVw`.

The v81 group includes:

- qf16/qf32 absolute value and negation from `hf`, `sf`, or same-qf inputs: `Q6_Vqf16_vabs_Vhf`, `Q6_Vqf16_vabs_Vqf16`, `Q6_Vqf32_vabs_Vqf32`, `Q6_Vqf32_vabs_Vsf`, `Q6_Vqf16_vneg_Vhf`, `Q6_Vqf16_vneg_Vqf16`, `Q6_Vqf32_vneg_Vqf32`, `Q6_Vqf32_vneg_Vsf`.
- qf conversion/equality-style wrappers: `Q6_Vbf_equals_Wqf32`, `Q6_V_equals_Vqf16`, `Q6_Vh_equals_Vhf_rnd`, `Q6_Wqf16_equals_V`, `Q6_Vqf16_equals_Vhf`, `Q6_Vqf16_equals_Vqf16`, `Q6_Vqf32_equals_Vqf32`, `Q6_Vqf32_equals_Vsf`.
- half/single floating equality predicate APIs: `Q6_Q_vcmp_eq_VhfVhf`, `Q6_Q_vcmp_eqand_QVhfVhf`, `Q6_Q_vcmp_eqor_QVhfVhf`, `Q6_Q_vcmp_eqxacc_QVhfVhf`, `Q6_Q_vcmp_eq_VsfVsf`, `Q6_Q_vcmp_eqand_QVsfVsf`, `Q6_Q_vcmp_eqor_QVsfVsf`, `Q6_Q_vcmp_eqxacc_QVsfVsf`.
- Integer log2 extraction to word vectors: `Q6_Vw_vilog2_Vhf`, `Q6_Vw_vilog2_Vqf16`, `Q6_Vw_vilog2_Vqf32`, `Q6_Vw_vilog2_Vsf`.
- Mixed qf subtraction and vector alignment: `Q6_Vqf16_vsub_VhfVqf16`, `Q6_Vqf32_vsub_VsfVqf32`, `Q6_V_valign4_VVR`.

## Control Flow

There is no runtime control flow. Compile-time selection is controlled by `#if __HVX_ARCH__ >= 73`, `>= 79`, or `>= 81`; a macro is visible only when the configured HVX architecture satisfies its guard.

Macro expansion is direct for most entries: the macro forwards its parameters to one Clang builtin wrapper. Predicate comparison macros are compound: they call the comparison builtin, convert an input predicate to vector form when needed with `__builtin_HEXAGON_V6_vandvrt`, and convert the result back to predicate form with `__builtin_HEXAGON_V6_vandqrt(..., -1)`.

The physical declaration order follows increasing ISA generation and then related operation families. After the final v81 macro, the chunk closes the `#ifdef __HVX__` region and the header guard.

## State And Data Model

This chunk does not own mutable state. It models HVX register-level values through typedef names established earlier in the header:

- `HVX_Vector` for single vector registers.
- `HVX_VectorPair` for double-vector results/accumulators.
- `HVX_VectorPred` for predicate registers.
- `Word32` for scalar register/immediate-like arguments such as `Rt`.

The operation domain is mostly floating and quantized vector data: `sf`, `bf`, `f8`, `hf`, `qf16`, and `qf32` lanes. Macro names and comment prototypes encode the effective lane interpretation, but the C macro type surface remains mostly `HVX_Vector`; consumers must select the correct macro for the intended representation.

Predicate state uses an internal representation conversion pattern. Compare macros return `HVX_VectorPred`, but the underlying compound expression passes predicate vectors through `vandvrt`/`vandqrt` with `-1`. Accumulating predicate forms (`and`, `or`, `xacc`) consume an existing `Qx` predicate and combine it with a fresh comparison.

## Dependencies

This chunk depends on earlier header context outside the requested range:

- Include guard and `#ifdef __HVX__` opening are outside this slice.
- The `__BUILTIN_VECTOR_WRAP` macro is defined earlier and determines how Clang builtins are wrapped for HVX vector length mode.
- `HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`, and `Word32` type definitions are earlier in the header or in included Hexagon headers.
- The chunk begins after the opening metadata for `Q6_Vsf_equals_Vw`; the complete comment/prototype block crosses the previous chunk boundary.

It also depends on Clang/LLVM Hexagon builtins such as `__builtin_HEXAGON_V6_vconv_sf_w`, `vgtbf`, `vandvrt`, `vandqrt`, `vcvt_hf_f8`, `vmpy_rt_qf16`, `veqhf`, `veqsf`, `vilog2_qf32`, and related names. The repo's `stdarch-gen-hexagon/src/main.rs` identifies this header as sourced from LLVM `22.1.0-rc1`.

For Rust generation, `stdarch-gen-hexagon/src/main.rs` parses this header into `IntrinsicInfo` records and filters by `MAX_SUPPORTED_ARCH: u32 = 79`. Therefore the v73 and v79 macros in this chunk are within the current generator cap, while the visible v81 macro family is parsed source data but should be filtered out unless the generator cap changes.

## Risks And Review Notes

- The line range starts inside a comment block. A per-chunk parser that assumes every macro block starts with its `#if` and complete comment could miss `Q6_Vsf_equals_Vw` or assign incomplete metadata.
- The `#endif` comments say `__HEXAGON_ARCH___ >= N` while the actual guards use `__HVX_ARCH__ >= N`. This appears to be inherited/generated comment text, but any tooling should trust the preprocessor guard, not the comment.
- Compound predicate macros have nested builtin calls and implicit predicate/vector representation conversions. Rust generation needs special handling for `HVX_VectorPred` versus `HVX_Vector`; simple one-builtin parsing is insufficient for these entries.
- `Q6_*` names do not always expose the full data representation through C types because many signatures are just `HVX_Vector`. Misusing `hf`, `f8`, `bf`, `qf16`, `qf32`, or `sf` variants can compile but produce wrong hardware semantics.
- v81 entries are present in the header but above the generator's current `MAX_SUPPORTED_ARCH` of 79. Accidentally generating them without rustc target-feature support would likely create unavailable `hvxv81` target-feature references or unsupported LLVM builtin calls.
- Scalar `Word32 Rt` operands appear in qf extension and multiply forms. The header does not express whether these operands must be immediate-range, lane-packed, or constrained beyond `Word32`; that semantic must come from Hexagon ISA/LLVM builtin documentation.
- The final `#endif`s are part of the requested range. Any edit or code generation that drops or duplicates them would break the whole header's preprocessor structure.

## Unresolved Cross-Chunk References

- Previous chunk: contains the opening `#if __HVX_ARCH__ >= 73`, assembly syntax, and C prototype for `Q6_Vsf_equals_Vw`; this chunk only contains the tail of that documentation plus the macro definition.
- Earlier header context: contains type aliases, `__BUILTIN_VECTOR_WRAP`, header guards, and lower-architecture HVX intrinsic families that establish the repeated macro pattern.
- Generator implementation: `sources/rust/library/stdarch/crates/stdarch-gen-hexagon/src/main.rs` parses these macros and filters architectures above v79; detailed generated Rust behavior for each macro is outside this source chunk.
- Generated Rust modules: `sources/rust/library/stdarch/crates/core_arch/src/hexagon/v64.rs` and `v128.rs` contain generated wrappers for supported entries, but v81 support is unresolved from this chunk alone.
- LLVM/Clang backend: exact semantics, operand constraints, and availability of every `__builtin_HEXAGON_V6_*` dependency are external to this header slice.
