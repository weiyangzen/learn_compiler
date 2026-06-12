# Research: sources/gcc/gcc/config/aarch64/tuning_models/ampere1.h

## Purpose
Defines the Ampere-1 tuning profile with custom Advanced SIMD costs, aligned LDP/STP policy, and FMA-related extra tuning flags.

## Important APIs/Data Structures
Exports `ampere1_advsimd_vector_cost`, `ampere1_vector_cost`, `ampere1_prefetch_tune`, and `ampere1_tunings`.

## Control Flow
The file uses shared generic address/branch/regmove tables but overrides vector costs, prefetch geometry, issue rate, fusion flags, and tune flags such as `AARCH64_EXTRA_TUNE_AVOID_CROSS_LOOP_FMA` and `AARCH64_EXTRA_TUNE_FULLY_PIPELINED_FMA`.

## Dependencies
Depends on `generic.h` and external `ampere1_extra_costs`.

## Integration Points
Acts as the base donor for `ampere1a.h` and shares prefetch/vector-policy themes with `ampere1b.h`. The selected tune influences vectorizer costs and instruction-fusion heuristics.

## Risks
Because Ampere variants derive from related but not identical behavior, reusing this model too broadly can miscost vector operations or FMA scheduling. Aligned LDP/STP policy is another behavior-sensitive knob.

## Test/Build Signals
Signals include `-mcpu=ampere1` regressions, vector cost-model tests, and checks that derived variant headers still compile against the shared exported symbols.
