# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversev3.h

## Purpose
Defines the Neoverse V3 tuning model with modern fixed-width `SVE_128` vector costs and wide scalar/vector issue assumptions.

## Important APIs/Data Structures
Exports `neoversev3_regmove_cost`, `neoversev3_advsimd_vector_cost`, `neoversev3_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `neoversev3_vec_issue_info`, `neoversev3_vector_cost`, and `neoversev3_tunings`.

## Control Flow
The file is declarative. It sets issue rate 10, `SVE_128`, modern Neoverse fusion, and tune flags including avoid-predicate-RMW and avoid-LDAPUR, but leaves `dispatch_constraints` null.

## Dependencies
Depends on `generic.h`, Armv9 donor tables, and external `cortexa76_extra_costs`.

## Integration Points
This is the primary V3 tune entry for vectorizer/scheduler heuristics and is numerically close to `cortexx925`/`neoversev3ae`, making it part of the same modern cost-model family.

## Risks
Close similarity to neighboring modern profiles raises copy-drift risk. Since dispatch scheduling is not separately modeled here, the issue tables must carry most of the throughput story accurately.

## Test/Build Signals
Signals are V3-specific codegen regressions and vector-cost/issue-model tests.
