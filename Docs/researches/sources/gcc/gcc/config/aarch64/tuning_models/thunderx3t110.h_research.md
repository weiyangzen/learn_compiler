# Research: sources/gcc/gcc/config/aarch64/tuning_models/thunderx3t110.h

## Purpose
Defines the ThunderX3 T110 tuning profile with custom address, regmove, vector, and prefetch tables and a higher issue rate than earlier ThunderX cores.

## Important APIs/Data Structures
Exports `thunderx3t110_addrcost_table`, `thunderx3t110_regmove_cost`, `thunderx3t110_advsimd_vector_cost`, `thunderx3t110_vector_cost`, `thunderx3t110_prefetch_tune`, and `thunderx3t110_tunings`.

## Control Flow
The file is a static initializer set: no SVE, issue rate 6, ALU-branch/CBZ fusion, weak autoprefetching, and distinct vector costs including expensive stores/permutations.

## Dependencies
Depends on `generic.h` and external `thunderx3t110_extra_costs`.

## Integration Points
Selected through the CPU/tune tables to drive codegen heuristics for ThunderX3 implementations.

## Risks
The profile changes many cost knobs simultaneously, making regressions hard to localize if behavior drifts. It also sits close to ThunderX2 but is not donor-based, so manual divergence must be preserved.

## Test/Build Signals
Signals include ThunderX3-specific codegen regressions and vector/address-cost tests.
