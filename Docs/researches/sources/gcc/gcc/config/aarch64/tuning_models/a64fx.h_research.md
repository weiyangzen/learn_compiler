# Research: sources/gcc/gcc/config/aarch64/tuning_models/a64fx.h

## Purpose
Defines the A64FX-specific tuning profile, emphasizing wide SVE-512 execution, expensive gathers/reductions, and a stronger prefetch model.

## Important APIs/Data Structures
Key exports are `a64fx_addrcost_table`, `a64fx_regmove_cost`, `a64fx_advsimd_vector_cost`, `a64fx_sve_vector_cost`, `a64fx_vector_cost`, `a64fx_prefetch_tune`, and `a64fx_tunings`.

## Control Flow
The file is declarative. It assigns high FP/vector costs, `SVE_512`, issue rate 7, stronger cache-size hints, and A64FX-specific extra costs while leaving dispatch constraints null.

## Dependencies
Depends on `generic.h`, AArch64 tuning struct definitions, and an external `a64fx_extra_costs`.

## Integration Points
`a64fx_tunings` is consumed when users select the A64FX CPU/tune model. The cost tables influence vectorizer profitability, spill choices, memory-operation heuristics, and SVE width-sensitive codegen.

## Risks
The model encodes very distinctive hardware behavior; if reused incorrectly or kept stale, it can badly bias vectorization and prefetch decisions. Wide-SVE assumptions are particularly sensitive to backend changes.

## Test/Build Signals
Useful signals are `-mcpu=a64fx` codegen regressions, vector cost-model tests, and performance-focused comparisons on SVE-512 workloads.
