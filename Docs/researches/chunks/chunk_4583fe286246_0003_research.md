# Chunk Research: chunk_4583fe286246_0003

Source path: `sources/gcc/gcc/config/i386/i386-builtin.def`  
Line range: 3332-3907

## Scope

This chunk is a macro-table segment of GCC's i386 builtin definition file. It does not define executable functions directly; it contributes records consumed by repeated definitions of `BDESC_FIRST`, `BDESC`, and `BDESC_END` elsewhere in the compiler build. Each record maps an x86 builtin name to ISA feature guards, an RTL pattern code, an `IX86_BUILTIN_*` enum value, an optional operation selector, and a function type descriptor.

The visible chunk contains:

- The tail of the previous `ARGS` table for AVX10.2 masked conversion and min/max builtins, ending at line 3373.
- The full visible `ROUND_ARGS` table from line 3376 through line 3703.
- The full visible `MULTI_ARG` table from line 3706 through line 3890.
- The complete visible `CET` table from line 3893 through line 3907.

## APIs and Builtin Surface

The table entries expose `__builtin_ia32_*` compiler builtins. The chunk uses a stable record shape:

- Feature guards: first and second option-mask fields, such as `OPTION_MASK_ISA_AVX512F`, `OPTION_MASK_ISA2_AVX512FP16`, `OPTION_MASK_ISA2_AVX10_2`, `OPTION_MASK_ISA_XOP`, and `OPTION_MASK_ISA_SHSTK`.
- RTL expansion selector: `CODE_FOR_*`, including generated machine-description names such as `CODE_FOR_avx512f_fmadd_v8df_mask_round`, `CODE_FOR_avx10_2_vcvttpd2dqsv8df_mask_round`, `CODE_FOR_xop_maskcmpv16qi3`, and CET-specific patterns such as `CODE_FOR_saveprevssp`.
- Public builtin spelling: string literals like `__builtin_ia32_addpd512_mask`, `__builtin_ia32_vfmaddps512_mask`, `__builtin_ia32_vpcomeqb`, and `__builtin_ia32_rdsspd`.
- Builtin enum: `IX86_BUILTIN_*` constants that must align with enum generation and later lookup code.
- Operation selector: usually `UNKNOWN`, but comparison groups use selectors such as `EQ`, `NE`, `LT`, `LE`, `GT`, `GE`, unsigned variants `LTU`/`LEU`/`GTU`/`GEU`, and XOP true/false selectors cast from `enum rtx_code`.
- Function type descriptor: `*_FTYPE_*` or `MULTI_ARG_*` identifiers describing the builtin signature.

The `ROUND_ARGS` API surface covers AVX512F, AVX512DQ, AVX512FP16, and AVX10.2 operations with explicit rounding/immediate operands. Major families include arithmetic, comparisons, conversions, division, fixup, getexp/getmant, min/max, reduce/range/rndscale/scalef, square root, FMA variants, and half-precision conversion and complex multiply-add variants.

The `MULTI_ARG` API surface covers FMA4/FMA, XOP multiply-accumulate, rotate/shift, fractional extraction, horizontal add/subtract, vector comparisons, XOP predicate true/false builtins, and `vpermil2*` builtins. These entries primarily use `MULTI_ARG_*` type descriptors rather than the more explicit vector signature descriptors used in the rounding table.

The `CET` API surface covers Control-flow Enforcement Technology shadow-stack builtins: `rdsspd`, `rdsspq`, `incsspd`, `incsspq`, `saveprevssp`, `rstorssp`, `wrssd`, `wrssq`, `wrussd`, `wrussq`, `setssbsy`, and `clrssbsy`.

## Control Flow

The only local control flow is table sequencing through macro sentinels:

- Lines 3332-3370 continue an already-open `ARGS` section, so the start marker is outside this chunk.
- Line 3373 closes `ARGS` and moves to `ROUND_ARGS`.
- Line 3376 starts `ROUND_ARGS` with `BDESC_FIRST (round_args, ROUND_ARGS, ...)`.
- Line 3703 closes `ROUND_ARGS` and moves to `MULTI_ARG`.
- Line 3706 starts `MULTI_ARG` with `BDESC_FIRST (multi_arg, MULTI_ARG, ...)`.
- Line 3890 closes `MULTI_ARG` and moves to `CET`.
- Line 3893 starts `CET` with `BDESC_FIRST (cet, CET, ...)`.
- Line 3907 closes `CET` and moves to `MAX`.

There is no runtime branching inside the chunk. Conditional availability is data-driven through ISA masks. Later builtin initialization and expansion code is expected to iterate these generated tables, register builtins only when target features are available, and use the enum plus `CODE_FOR_*` pattern to expand calls.

## State and Invariants

The state encoded here is declarative compiler metadata. Important invariants visible in the chunk:

- Section order is meaningful. `BDESC_END (ARGS, ROUND_ARGS)`, `BDESC_END (ROUND_ARGS, MULTI_ARG)`, `BDESC_END (MULTI_ARG, CET)`, and `BDESC_END (CET, MAX)` define table boundaries used by downstream consumers.
- ISA masks must match the instruction family. For example, AVX512FP16 records place `OPTION_MASK_ISA2_AVX512FP16` in the second mask field, while most AVX512F/DQ and XOP/FMA entries use the first field.
- 64-bit-only scalar integer conversions and CET `q` forms combine the feature mask with `OPTION_MASK_ISA_64BIT`.
- Mask operand widths in function descriptors must match vector width and builtin mask type: examples include `UQI`, `UHI`, and `USI` forms for 128/256/512-bit lane masks.
- `_mask`, `_mask3`, and `_maskz` variants must map to distinct `CODE_FOR_*` and `IX86_BUILTIN_*` entries where the instruction semantics differ.
- XOP comparison rows intentionally reuse a small set of `CODE_FOR_xop_maskcmp*` patterns while changing the operation selector and builtin enum.

## Dependencies

This chunk depends on definitions outside the chunk:

- Macro definitions for `BDESC_FIRST`, `BDESC`, and `BDESC_END`.
- ISA option masks from the i386 option machinery, including `OPTION_MASK_ISA_AVX512F`, `OPTION_MASK_ISA_AVX512DQ`, `OPTION_MASK_ISA_FMA`, `OPTION_MASK_ISA_FMA4`, `OPTION_MASK_ISA_XOP`, `OPTION_MASK_ISA_SHSTK`, `OPTION_MASK_ISA_64BIT`, and second-word masks such as `OPTION_MASK_ISA2_AVX512FP16` and `OPTION_MASK_ISA2_AVX10_2`.
- Generated machine-description pattern enums named by `CODE_FOR_*`.
- Builtin enum constants named by `IX86_BUILTIN_*`.
- Function type descriptors such as `V16SF_FTYPE_V16SF_V16SF_V16SF_HI_INT`, `INT64_FTYPE_V2DF_INT`, `MULTI_ARG_3_SF`, and `VOID_FTYPE_UINT64_PVOID`.
- RTL operation code values such as `EQ`, `NE`, `LT`, `LE`, `GT`, `GE`, unsigned comparison selectors, `PCOM_FALSE`, and `PCOM_TRUE`.

## Risks

- The chunk starts mid-section. The first AVX10.2 entries at lines 3332-3370 cannot be fully understood without the earlier `BDESC_FIRST` and preceding `ARGS` entries.
- Signature mismatches are high risk because these rows are repetitive and visually similar. A wrong `FTYPE` descriptor can expose an ABI/type mismatch to front ends or headers even if the RTL pattern exists.
- Mask-width mismatches are particularly easy in AVX512FP16 and AVX10.2 entries where vector sizes and mask scalar types vary between `UQI`, `UHI`, and `USI`.
- Feature-mask placement matters. Some newer ISA masks are in the second option-mask field; placing them in the first field would silently change availability gating.
- Some CET entries use `CODE_FOR_nothing`, meaning expansion likely has special-case logic elsewhere. These rows are more coupled to non-table code than ordinary machine-pattern-backed builtins.
- FMA/FMA4 entries deliberately mix shared builtins under combined masks and feature-specific scalar forms. Altering a mask could change which builtin spelling is visible under FMA, FMA4, or both.
- XOP comparison builtins reuse pattern codes with different selector operands. Incorrect selector values would compile to the wrong comparison while still looking structurally valid.

## Unresolved Cross-Chunk References

- The opening `ARGS` section and the `BDESC_FIRST` for the entries at lines 3332-3370 are outside this chunk.
- The definitions and expansion behavior for `BDESC_*` macros are outside this file segment.
- The machine descriptions that define all referenced `CODE_FOR_*` values are outside this chunk and must be checked to validate operand order, mask behavior, and rounding immediate semantics.
- The enum declaration or generation site for `IX86_BUILTIN_*` is outside this chunk; duplicate or missing enum values cannot be ruled out from this segment alone.
- Type descriptor definitions are not visible here, so this chunk cannot independently prove that each builtin's declared signature matches corresponding intrinsics headers.
- CET builtins with `CODE_FOR_nothing` require external expansion logic review to determine whether they lower to inline assembly, unspecs, or target-specific expanders.
