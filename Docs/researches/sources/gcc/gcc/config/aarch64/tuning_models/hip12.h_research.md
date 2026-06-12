# Research: sources/gcc/gcc/config/aarch64/tuning_models/hip12.h

## Purpose
Defines the HIP12 tuning model with explicit SVE-256 costs and detailed vector issue-width metadata.

## Important APIs/Data Structures
Exports `hip12_addrcost_table`, `hip12_regmove_cost`, `hip12_advsimd_vector_cost`, `hip12_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `hip12_vec_issue_info`, `hip12_vector_cost`, and `hip12_tunings`.

## Control Flow
The file is declarative. It models large reduction and gather costs for 256-bit SVE, sets issue rate 8, and uses Armv8-style generic prefetching while enabling base and matched-vector-throughput tune flags.

## Dependencies
Depends on `generic.h`, `generic_armv8_a_prefetch_tune`, and external `hip12_extra_costs`.

## Integration Points
This tune model supplies detailed cost information to vectorization and scheduling heuristics without adding a standalone dispatch callback.

## Risks
The aggressive SVE-specific numbers are sensitive to hardware assumptions; mis-modeling reductions or gathers can skew vectorization heavily. The mixture of custom costs with shared prefetch donors is another potential mismatch point.

## Test/Build Signals
Signals include `-mcpu=hip12` vector-cost regressions, compile coverage of issue-info nesting, and performance-oriented SVE heuristic tests.
