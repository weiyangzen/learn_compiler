# Research: sources/gcc/gcc/config/aarch64/tuning_models/thunderx2t99.h

## Purpose
Defines the ThunderX2 T99 tuning model with custom address, regmove, vector, and prefetch costs for the Vulcan-class core.

## Important APIs/Data Structures
Exports `thunderx2t99_addrcost_table`, `thunderx2t99_regmove_cost`, `thunderx2t99_advsimd_vector_cost`, `thunderx2t99_vector_cost`, `thunderx2t99_prefetch_tune`, and `thunderx2t99_tunings`.

## Control Flow
The initializer encodes `SVE_NOT_IMPLEMENTED`, issue rate 4, moderate fusion including CBZ, and weak autoprefetching while using noticeably different FP/vector costs from the original ThunderX profile.

## Dependencies
Depends on `generic.h` and external `thunderx2t99_extra_costs`.

## Integration Points
This tune profile steers vectorization, spill heuristics, addressing-mode choices, and prefetch assumptions for ThunderX2-class targets.

## Risks
The model has many local numeric overrides, so stale performance assumptions can mislead multiple heuristics at once. The "Vulcan" comment shows vendor/core naming differences that can also confuse maintenance.

## Test/Build Signals
Signals are `-mcpu=thunderx2t99` regressions and cost-model tests for vector and address heuristics.
