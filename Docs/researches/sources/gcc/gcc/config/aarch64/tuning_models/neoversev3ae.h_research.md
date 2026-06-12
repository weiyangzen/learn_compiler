# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversev3ae.h

## Purpose
Defines the Neoverse V3AE tuning variant, a close sibling of V3 with slightly different SVE reduction-cost assumptions.

## Important APIs/Data Structures
Exports `neoversev3ae_regmove_cost`, `neoversev3ae_advsimd_vector_cost`, `neoversev3ae_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `neoversev3ae_vec_issue_info`, `neoversev3ae_vector_cost`, and `neoversev3ae_tunings`.

## Control Flow
The file is a static cost model. It keeps `SVE_128`, issue rate 10, modern Neoverse fusion, and the same top-level tune flags as V3, but changes some SVE reduction costs in the detailed tables.

## Dependencies
Depends on `generic.h`, Armv9 donor tables, and external `cortexa76_extra_costs`.

## Integration Points
This is an AE-flavored tune variant in the same family as V3, intended to tweak vector heuristics without introducing a separate dispatch callback layer.

## Risks
Because it is so similar to `neoversev3.h`, maintaining intentional differences is the key risk. Small numeric mismatches can easily be lost or accidentally copied over.

## Test/Build Signals
Signals include codegen regressions for the AE tune target and targeted vector-cost comparisons against plain V3.
