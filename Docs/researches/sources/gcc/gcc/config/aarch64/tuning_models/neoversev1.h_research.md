# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversev1.h

## Purpose
Defines the Neoverse V1 tuning model with explicit SVE-256 cost tables and issue-width metadata.

## Important APIs/Data Structures
Exports `neoversev1_addrcost_table`, `neoversev1_regmove_cost`, `neoversev1_advsimd_vector_cost`, `neoversev1_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `neoversev1_vec_issue_info`, `neoversev1_vector_cost`, and `neoversev1_tunings`.

## Control Flow
The file is a static initializer set: it models wide-SVE reductions/gathers, `SVE_256`, issue rate 3, and modern Neoverse tune flags including avoid-predicate-RMW and matched vector throughput.

## Dependencies
Depends on `generic.h`, generic Armv9 prefetch helpers, and external `cortexa76_extra_costs`.

## Integration Points
Feeds vectorizer and scheduler heuristics for the V1 profile and donates several tables to `neoverse512tvb.h`.

## Risks
Because later profiles reuse pieces of this file, any changes here can ripple into those descendants. The SVE cost model is detailed enough that stale assumptions can affect major optimization choices.

## Test/Build Signals
Signals include `-mcpu=neoversev1` regressions, vector cost-model tests, and successful compilation of dependent donor-based headers.
