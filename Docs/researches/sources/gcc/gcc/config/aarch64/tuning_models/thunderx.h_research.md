# Research: sources/gcc/gcc/config/aarch64/tuning_models/thunderx.h

## Purpose
Defines the original ThunderX tuning model with custom regmove/vector costs, disabled autoprefetch, and aligned LDP/STP policy.

## Important APIs/Data Structures
Exports `thunderx_regmove_cost`, `thunderx_advsimd_vector_cost`, `thunderx_vector_cost`, `thunderx_prefetch_tune`, and `thunderx_tunings`.

## Control Flow
The file is declarative. It keeps `SVE_NOT_IMPLEMENTED`, issue rate 2, uses only `AARCH64_FUSE_ALU_BRANCH`, disables the autoprefetcher model, and enables `AARCH64_EXTRA_TUNE_CHEAP_SHIFT_EXTEND`.

## Dependencies
Depends on `generic.h` and external `thunderx_extra_costs`.

## Integration Points
Acts as both a direct ThunderX tune and a donor for `thunderxt88.h`. Its vector and prefetch tables shape heuristics for Cavium-family cores.

## Risks
Because `thunderxt88.h` reuses several donor objects from here, changes to ThunderX assumptions propagate outward. The disabled autoprefetch model is also a strong policy choice.

## Test/Build Signals
Signals include ThunderX codegen regressions, cost-model tests, and aggregate compilation of dependent wrappers.
