# Research: sources/gcc/gcc/config/aarch64/tuning_models/exynosm1.h

## Purpose
Defines the Exynos M1 tuning model with custom address, regmove, vector, approximation, and prefetch costs.

## Important APIs/Data Structures
Exports `exynosm1_addrcost_table`, `exynosm1_regmove_cost`, `exynosm1_advsimd_vector_cost`, `exynosm1_vector_cost`, `exynosm1_approx_modes`, `exynosm1_prefetch_tune`, and `exynosm1_tunings`.

## Control Flow
The initializer keeps `SVE_NOT_IMPLEMENTED`, issue rate 3, and basic fusion, but changes cost tables materially and enables approximation for sqrt and reciprocal sqrt through `exynosm1_approx_modes`.

## Dependencies
Depends on `generic.h` and external `exynosm1_extra_costs`.

## Integration Points
Affects both scalar and vector heuristics for Samsung's custom core, with approximation-mode choices feeding math-transformation decisions as well as cost modeling.

## Risks
Approximation-mode changes are semantically important and must stay consistent with backend legality checks. The high GP<->FP spill penalties also strongly influence register allocation choices.

## Test/Build Signals
Signals include Exynos-M1-specific codegen tests, approximation-related math optimization coverage, and vector-cost regressions.
