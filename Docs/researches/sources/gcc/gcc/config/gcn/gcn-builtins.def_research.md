# Research: sources/gcc/gcc/config/gcn/gcn-builtins.def

## Purpose
This definition file is the declarative registry of AMD GCN target builtins. It enumerates builtin IDs, user-visible names, argument/return type descriptors, and the expansion helper to use when registering and lowering those builtins.

## Important APIs/data structures
- Helper parameter-list macros: `_A1` through `_A5`, each terminated with `GCN_BTI_END_OF_PARAMS`.
- Repeated `DEF_BUILTIN(...)` entries describing:
  - flat memory load/store builtins,
  - math/vector builtins like `sqrt*`, `fabs*`, `floor*`, `ldexp*`, `frexp*`,
  - atomic compare-and-swap builtins `CMP_SWAP` and `CMP_SWAPLL`,
  - OpenMP/OpenACC helpers like `OMP_DIM_SIZE`, `OMP_DIM_POS`, `ACC_*`,
  - kernel-input builtins such as `KERNARG_PTR`, `DISPATCH_PTR`, `GET_STACK_LIMIT`.
- Generator macro uses: `DEF_BUILTIN_BINOP_INT_FP (ADD|SUB|AND|IOR|XOR, ...)` for bulk family expansion.

## Control flow
The file has no direct runtime flow. Instead:
- GCC includes it under different macro definitions to build builtin enums, metadata tables, and registration logic.
- During builtin initialization, each `DEF_BUILTIN` entry becomes a registered target builtin with a specific signature and lowering helper.
- During expansion, most listed builtins route through `gcn_expand_builtin_1`, while some use `CODE_FOR_*` pattern IDs directly when available.

## Dependencies
- Requires surrounding include contexts to define `DEF_BUILTIN`, `DEF_BUILTIN_BINOP_INT_FP`, builtin type IDs like `GCN_BTI_V64SI`, and expander helpers such as `gcn_expand_builtin_1`.
- Couples to machine-description pattern codes such as `CODE_FOR_flat_load_v64si`, `CODE_FOR_oacc_dim_size`, and similar `CODE_FOR_*` IDs.

## Integration points
- Central integration seam between front-end builtin exposure and backend instruction selection.
- Used by both generic target builtin registration and GCN-specific OpenACC/OpenMP lowering.
- Compare-and-swap builtins are consumed by `gcn-tree.cc` for reduction expansion.

## Risks
- Builtin IDs, names, and signatures must stay synchronized with expander code and machine patterns; mismatches lead to registration errors or wrong lowering.
- Because some builtins use `-1` instead of a concrete `CODE_FOR_*`, expansion depends entirely on manual helper logic.
- Bulk-generated arithmetic builtin families can hide signature inconsistencies if the macro definitions change.

## Test/build signals
- Successful backend build confirms macro expansion consistency.
- Builtin tests should validate type checking, intrinsic availability, and emitted GCN instructions for loads/stores, atomics, and OpenACC/OpenMP helpers.
