# Research: sources/gcc/gcc/config/aarch64/tuning_models/generic_armv9_a.h

## Purpose
Defines a scalable-SVE-capable generic Armv9-A tuning model with richer vector issue accounting than the older generic profiles.

## Important APIs/Data Structures
Exports `generic_armv9_a_addrcost_table`, `generic_armv9_a_regmove_cost`, Advanced SIMD and SVE cost tables, scalar/Advsimd/SVE issue descriptors, `generic_armv9_a_vec_issue_info`, `generic_armv9_a_vector_cost`, `generic_armv9a_prefetch_tune`, and `generic_armv9_a_tunings`.

## Control Flow
The file is initializer-driven. It models scalable SVE (`SVE_SCALABLE`), nontrivial gather/reduction costs, per-class issue limits, and tuned fusion/reassociation flags appropriate for modern Armv9 cores, but leaves `dispatch_constraints` null.

## Dependencies
Depends on `generic.h`, `generic_armv8_a.h`, and AArch64 vector-issue structs. Many later cores in this work item inherit whole sections of these tables.

## Integration Points
Used directly as a generic Armv9 tune and indirectly by cores like Fujitsu Monaka, Neoverse N2/N3-related profiles, Cortex-X925, and Olympus through shared tables or prefetch settings.

## Risks
This is a high-leverage donor model: errors in issue widths or gather/reduction costing can distort vectorizer and scheduler decisions across many descendants. It also encodes modern assumptions that older Armv9 implementations may not match.

## Test/Build Signals
Signals include vectorizer cost regressions under generic Armv9 tuning, successful consumers of its shared tables, and compile coverage for the nested issue-info structures.
