# Research: sources/gcc/gcc/config/aarch64/tuning_models/generic.h

## Purpose
Defines the baseline AArch64 tuning model used directly for generic targets and as a donor of shared cost tables to many CPU-specific tuning headers.

## Important APIs/Data Structures
Exports `generic_addrcost_table`, `generic_regmove_cost`, `generic_advsimd_vector_cost`, `generic_sve_vector_cost`, `generic_vector_cost`, `generic_branch_cost`, `generic_approx_modes`, `generic_prefetch_tune`, and the aggregate `generic_tunings`.

## Control Flow
There is no runtime algorithm. The file is a declarative set of static initializers that choose default address costs, spill penalties, vector costs, branch costs, disabled prefetch behavior, `SVE_NOT_IMPLEMENTED`, and conservative reassociation/fusion flags.

## Dependencies
Depends on AArch64 backend cost structure definitions and referenced symbols like `cortexa57_extra_costs`, `AARCH64_FUSE_BASE`, and `AARCH64_EXTRA_TUNE_CSE_SVE_VL_CONSTANTS`.

## Integration Points
`generic_tunings` is one legal `-mtune` profile, and the individual tables are reused heavily by more specific tuning headers that override only selected pieces.

## Risks
Because this is the fallback model, poor defaults propagate widely. Shared-table reuse also means changing a "generic" cost can silently alter many derived CPU models.

## Test/Build Signals
Signals come from generic AArch64 codegen regressions and from compile coverage of all headers that include `generic.h`. Many downstream tuning headers indirectly validate these symbols by referencing them.
