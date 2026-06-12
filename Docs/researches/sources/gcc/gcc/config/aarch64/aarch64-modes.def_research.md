# Research: sources/gcc/gcc/config/aarch64/aarch64-modes.def

## Purpose
This definition file declares AArch64-specific machine modes used by GCC for condition codes, scalar FP formats, Neon vectors, SVE vectors, opaque multi-register containers, and other target-only representations.

## Important APIs/data structures
- Condition-code modes such as `CCFP`, `CC_NZC`, `CC_Z`, `CC_C`, `CC_ADC`, and `CC_V` capture AArch64 flag semantics.
- Scalar floating modes include `HF`, `BF`, and later `TF`, with explicit format adjustments.
- Vector declarations cover fixed-width Neon modes, opaque pair/struct modes like `V2x4QI`, and scalable SVE `VNx*` families.
- Helper macros such as `VECTOR_MODES`, `VECTOR_MODE_WITH_PREFIX`, `VECTOR_BOOL_MODE`, `ADJUST_NUNITS`, and `ADJUST_ALIGNMENT` drive code generation from this file.
- Integer container modes like `OI`, `CI`, and `XI` support large or opaque register groupings.

## Control flow
- The file is declarative rather than procedural. GCC’s mode-generation machinery includes it with macro definitions that turn each declaration into enum values, tables, and mode metadata.
- Comments document why some modes exist, such as `CC_Cmode` for add-carry overflow semantics and `V2x4QI` for load/store pair patterns.
- Repeated macro blocks define families of Advanced SIMD structure modes and SVE scalable modes with shared sizing/alignment logic.

## Dependencies
- Consumed by GCC’s generic mode-building infrastructure.
- References AArch64-specific quantities like `aarch64_sve_vg`, `ieee_half_format`, and `arm_bfloat_half_format`.
- Encodes assumptions used by backend code that reasons about pair modes, predicate modes, and scalable vector widths.

## Integration points
- Used indirectly by nearly every AArch64 backend component that tests machine modes, including pair fusion, vector builtins, instruction recognition, and cost modeling.
- The `V2x4QI`/related pair modes visibly integrate with `aarch64-ldp-fusion.cc`.
- SVE predicate and data modes underpin the builtin-definition files and speculation/scheduling logic that inspects condition-code modes.

## Risks
- Mode additions or changes propagate widely; incorrect `ADJUST_NUNITS` or alignment values can corrupt ABI layout, register allocation, or instruction legality.
- The file encodes subtle AArch64 flag semantics; changing CC-mode definitions would ripple into compare/branch correctness.
- Some modes are intentionally “not intended” for normal reg/mem transfer, so misuse elsewhere is a latent hazard.

## Test/build signals
- This file is foundational build input for GCC mode generation, so breakage usually appears as broad compile failures or target test regressions.
- Heavy comments about semantics and special cases indicate it is part of the backend’s core contract rather than optional tuning.
- Any regression is likely to surface across codegen, vectorizer, and builtin tests rather than isolated unit coverage.
