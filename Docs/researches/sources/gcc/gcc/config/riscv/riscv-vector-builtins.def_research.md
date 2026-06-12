# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins.def

## Purpose

This file is a declarative inventory for the RISC-V vector intrinsic type system. It does not implement behavior directly; instead it supplies macro-driven records for RVV scalar/vector/mask/tuple types, operand suffix families, predication suffixes, base-type aliases, function-type remapping indexes, and fixed-point or floating-point rounding enums. Other compilation units include this file multiple times with different macro definitions to generate enums, tables, and registration metadata.

## Important APIs/data structures

- `DEF_RVV_TYPE` is the primary vector-type record. Each entry carries the user-visible typedef name, ABI spelling, scalar category, machine mode, and suffix fragments used to build intrinsic names and `vsetvli` mode names.
- `DEF_RVV_TUPLE_TYPE` extends the type inventory to segmented load/store tuple types, tracking the subpart vector type and `NF`.
- `DEF_RVV_OP_TYPE` enumerates operand suffix families such as `vv`, `vx`, `vi`, `vvm`, `fvv`, and wider grouped forms used to derive mangled intrinsic names and argument signatures.
- `DEF_RVV_PRED_TYPE` enumerates predication policy suffixes such as `ta`, `tu`, `tama`, `tumu`, and masked forms.
- `DEF_RVV_BASE_TYPE` declares reusable logical argument categories like `vector`, `scalar`, `mask`, pointer forms, reinterpretation forms, LMUL-transformed vectors, tuple subparts, and scalar helper types.
- `DEF_RVV_TYPE_INDEX` defines a large cross-type remapping lattice used by the intrinsic framework to map one vector type to related signed, unsigned, widened, truncated, interpreted, or tuple-subpart forms.
- `DEF_RVV_VXRM_ENUM` and `DEF_RVV_FRM_ENUM` provide the rounding-mode enumerators consumed by fixed-point and floating-point intrinsics.

## Control flow

This file has no runtime control flow. Its effective control flow is preprocessor-driven:

- A consumer defines one or more `DEF_*` macros.
- The consumer includes `riscv-vector-builtins.def`.
- Each entry expands into an enum constant, a table row, or another metadata artifact.
- The consumer undefines the macros and may include the file again for a different projection of the same source of truth.

The ordering of entries matters because downstream code uses the generated enums and arrays by index. The file first defines vector and tuple types, then operand and predication families, then base-type aliases and type remapping metadata, and finally rounding enums.

## Dependencies

- Relies on macro contracts supplied by includers, especially `riscv-vector-builtins.h`.
- Uses RISC-V RVV machine-mode names such as `RVVM1QI`, `RVVMF2HI`, and tuple-mode suffixes that must exist in the backend mode tables.
- Encodes feature assumptions such as `TARGET_MIN_VLEN > 32`, `TARGET_VECTOR_ELEN_64`, `TARGET_VECTOR_ELEN_FP_16`, and `TARGET_VECTOR_ELEN_BF_16` in comments and selected entries.
- Depends on consistent scalar category names like `int8`, `uint32`, `boolean`, and float/bfloat classes recognized by the builtin type builder.

## Integration points

- `sources/gcc/gcc/config/riscv/riscv-vector-builtins.h` includes this file repeatedly to generate enums and builtin-type plumbing.
- The declared type and suffix inventory feeds intrinsic name construction, overload resolution, and argument/return type selection.
- The tuple entries align with segment load/store support and must stay consistent with mode enablement in `riscv-vector-switch.def`.
- The rounding enums integrate with intrinsic families that model `vxrm` and `frm` operands or CSR side effects.

## Risks

- The file is index-sensitive. Reordering or inserting entries can silently change enum-to-table alignment in consumers.
- Type inventory consistency is manual. A new machine mode, tuple mode, or suffix family must be reflected everywhere the metadata is projected.
- The comments encode legality constraints like LMUL versus SEW or minimum VLEN, but the file itself does not enforce them mechanically.
- The `DEF_RVV_TYPE_INDEX` mapping surface is large; partial updates can break widening, narrowing, reinterpretation, or overloaded intrinsic resolution in non-obvious ways.

## Test/build signals

- Preprocessor or compile failures are the first signal when a consumer’s `DEF_*` macro signature no longer matches this file.
- Enum/table size mismatches or missing generated symbols in `riscv-vector-builtins.h` are strong indicators of drift.
- Targeted RVV intrinsic builds across different `-march` feature sets should show whether types appear or disappear as expected.
- Tuple, BF16, FP16, and ELEN=64 configurations are the most valuable coverage points because they exercise the most conditional inventory.
