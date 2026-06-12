# Research: sources/gcc/gcc/config/aarch64/tuning_models/ampere1b.h

## Purpose
Defines the Ampere-1B tuning model with stronger prefetching and adjusted Advanced SIMD costs relative to earlier Ampere variants.

## Important APIs/Data Structures
Exports `ampere1b_prefetch_tune`, `ampere1b_advsimd_vector_cost`, `ampere1b_vector_cost`, and `ampere1b_tunings`.

## Control Flow
The file is declarative. It keeps generic address/regmove/branch scaffolding but changes memmov costs, autoprefetcher strength, fusion flags, and vector costs to reflect the 1B core.

## Dependencies
Depends on `generic.h` and external `ampere1b_extra_costs`.

## Integration Points
Selected by the corresponding Ampere core entry and feeds GCC's vectorizer, instruction-fusion heuristics, and memory-operation tuning for that CPU.

## Risks
The main risk is confusion between Ampere1/1A/1B inheritance boundaries, since the family shares concepts but not identical vector and prefetch behavior.

## Test/Build Signals
Expected signals are compile/codegen tests for `-mcpu=ampere1b` and cost-sensitive vectorization regressions that differentiate it from `ampere1`.
