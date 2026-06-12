# Research: sources/gcc/gcc/config/aarch64/tuning_models/cortexx925.h

## Purpose
Defines a modern Cortex-X925 tuning model with custom Advanced SIMD and SVE costs, explicit vector issue-width tables, and Armv9-style tune flags.

## Important APIs/Data Structures
Exports `cortexx925_regmove_cost`, `cortexx925_advsimd_vector_cost`, `cortexx925_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `cortexx925_vec_issue_info`, `cortexx925_vector_cost`, and `cortexx925_tunings`.

## Control Flow
The file is initializer-based. It sets `SVE_128`, issue rate 10, detailed issue widths, and tune flags including VL-constant CSE, matched vector throughput, avoid-predicate-RMW, and avoid-LDAPUR behaviors.

## Dependencies
Depends on `generic.h`, shared Armv9 donor tables like `generic_armv9_a_addrcost_table`, and external `cortexa76_extra_costs`.

## Integration Points
Feeds vectorizer and scheduler heuristics for Cortex-X925 without adding a separate dispatch callback. It is structurally similar to Neoverse/V-family modern cores but with more aggressive widths.

## Risks
Issue-width and reduction/gather costs are highly architecture-specific. If these numbers drift, the vectorizer can make noticeably wrong profitability decisions on high-end cores.

## Test/Build Signals
Useful signals are codegen regressions for `-mcpu=cortex-x925`, vector-cost dumps, and compile coverage of the nested issue-info structures.
