# Research: sources/gcc/gcc/config/aarch64/tuning_models/qdf24xx.h

## Purpose
Defines the QDF24XX tuning model with custom address, regmove, vector, and prefetch parameters for a non-SVE core.

## Important APIs/Data Structures
Exports `qdf24xx_addrcost_table`, `qdf24xx_regmove_cost`, `qdf24xx_advsimd_vector_cost`, `qdf24xx_vector_cost`, `qdf24xx_prefetch_tune`, and `qdf24xx_tunings`.

## Control Flow
This is a static initializer set. The profile keeps `SVE_NOT_IMPLEMENTED`, issue rate 4, a small fusion set, weak autoprefetch, and notably aggressive post-modify/register-offset address costs plus a non-dynamic prefetch stride policy.

## Dependencies
Depends on `generic.h` and external `qdf24xx_extra_costs`.

## Integration Points
Influences vectorizer, prefetch, addressing-mode, and spill heuristics for the QDF24XX target model.

## Risks
The address-cost table is more specialized than many small wrapper models, so stale numbers can directly affect addressing-mode selection. Prefetch-stride policy is another high-leverage knob.

## Test/Build Signals
Signals are codegen regressions for QDF24XX tune selection and cost-model tests that exercise address and prefetch heuristics.
