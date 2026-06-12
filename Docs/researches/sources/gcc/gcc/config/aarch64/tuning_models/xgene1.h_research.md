# Research: sources/gcc/gcc/config/aarch64/tuning_models/xgene1.h

## Purpose
Defines the X-Gene 1 tuning model with custom address, regmove, vector, approximation, and prefetch settings, and acts as a donor for the eMAG profile.

## Important APIs/Data Structures
Exports `xgene1_addrcost_table`, `xgene1_regmove_cost`, `xgene1_advsimd_vector_cost`, `xgene1_vector_cost`, `xgene1_approx_modes`, `xgene1_prefetch_tune`, and `xgene1_tunings`.

## Control Flow
The file is declarative. It keeps `SVE_NOT_IMPLEMENTED`, issue rate 4, no fusion, no autoprefetcher model, and enables reciprocal-sqrt approximation only.

## Dependencies
Depends on `generic.h` and external `xgene1_extra_costs`.

## Integration Points
Used directly for X-Gene tuning and indirectly by `emag.h`, which inherits many of its tables.

## Risks
Because the profile is a donor for another core, changes propagate beyond X-Gene itself. Approximation settings are semantically important and must stay aligned with allowed backend transforms.

## Test/Build Signals
Signals include X-Gene-specific codegen regressions, approximation-related math optimization tests, and compile coverage of the eMAG donor relationship.
