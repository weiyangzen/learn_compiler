# Research: sources/gcc/gcc/config/riscv/riscv-vector-switch.def

## Purpose

This file is the declarative mode-enable table for the RISC-V vector backend. It encodes which RVV machine modes, tuple modes, and fixed-length VLS modes are available for a given target configuration, based on ELEN, floating-point support, BF16 support, and minimum vector length.

## Important APIs/data structures

- `ENTRY(MODE, REQUIREMENT, VLMUL, RATIO)` defines ordinary RVV mask or data vector modes together with the boolean legality condition, LMUL classification, and SEW/LMUL-derived ratio.
- `TUPLE_ENTRY(MODE, REQUIREMENT, SUBPART_MODE, NF, VLMUL, RATIO)` defines tuple modes used by segmented memory operations, tracking both the tuple cardinality and the subpart vector mode.
- `VLS_ENTRY(MODE, REQUIREMENT)` defines fixed-length vector modes whose legality depends on both `vls_mode_valid_p` and target size/feature constraints.
- The table covers mask modes, integer modes, BF16 and FP modes, tuple modes for QI/HI/BF/HF/SI/SF/DI/DF families, and a wide range of fixed-length VLS modes.

## Control flow

Like `riscv-vector-builtins.def`, this file is preprocessor data rather than executable code:

- A consumer defines `ENTRY`, `TUPLE_ENTRY`, and/or `VLS_ENTRY`.
- The consumer includes `riscv-vector-switch.def`.
- Each record expands into a switch case, table row, or other mode-registration artifact.
- The macros are undefined at the end so the same source can be reused by different consumers.

The logical ordering matters. The file starts with scalable RVV mask and data modes, then tuple modes needed for segmented operations, and ends with fixed-length VLS mode declarations.

## Dependencies

- Depends on target feature predicates such as `TARGET_VECTOR_ELEN_64`, `TARGET_VECTOR_ELEN_FP_16`, `TARGET_VECTOR_ELEN_FP_32`, `TARGET_VECTOR_ELEN_FP_64`, `TARGET_VECTOR_ELEN_BF_16`, and `TARGET_MIN_VLEN`.
- Uses RVV LMUL enumerators like `LMUL_1`, `LMUL_2`, `LMUL_4`, `LMUL_8`, `LMUL_F2`, `LMUL_F4`, and `LMUL_F8`.
- Relies on machine-mode names for scalable RVV modes and fixed-length VLS modes being defined elsewhere in the backend.
- Calls out `riscv_vector::vls_mode_valid_p` for VLS gating, so fixed-length legality is partly delegated to backend validation logic.

## Integration points

- Provides the backend’s single source of truth for mode legality under a chosen `-march` and minimum vector length.
- Must stay aligned with the type inventory in `riscv-vector-builtins.def`; exposing a builtin type whose machine mode is disabled would create an availability mismatch.
- Tuple-mode definitions support segmented load/store intrinsics and therefore align with the tuple typedefs and tuple-subpart metadata generated elsewhere.
- VLS entries feed the fixed-length vectorization path, which is also referenced by the RVV cost model when comparing VLA and VLS candidates.

## Risks

- The file encodes many near-duplicate legality conditions. Copy/paste drift between integer, float, BF16, tuple, and VLS families is an obvious maintenance hazard.
- A missing or incorrect `REQUIREMENT` silently changes frontend and backend capability exposure for a particular mode.
- The tuple section has shape-specific constraints on `NF` versus LMUL. If a tuple mode is added in one place but not another, segmented memory support can become internally inconsistent.
- Because this file is macro-expanded by consumers, mistakes often surface indirectly as missing cases or malformed generated tables rather than obvious local errors.

## Test/build signals

- Compile-time mode-registration failures or missing machine-mode references are the direct build signal.
- Targeted configuration tests across ELEN=32 versus ELEN=64, FP16/BF16 on versus off, and different `TARGET_MIN_VLEN` thresholds are the best way to validate the gating matrix.
- Intrinsic availability tests and vectorizer mode-selection tests should agree with this table; mismatches point to drift between mode gating and builtin/type registration.
- Tuple and VLS coverage are especially valuable because they exercise the largest conditional surface in the file.
