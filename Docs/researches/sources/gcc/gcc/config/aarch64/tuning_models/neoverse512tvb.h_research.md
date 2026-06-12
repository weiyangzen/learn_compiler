# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoverse512tvb.h

## Purpose
Defines a Neoverse profile specialized around variable 128/256-bit SVE throughput behavior while borrowing many donor tables from Neoverse V1 and generic Armv9.

## Important APIs/Data Structures
Exports `neoverse512tvb_sve_vector_cost`, `neoverse512tvb_sve_issue_info`, `neoverse512tvb_vec_issue_info`, `neoverse512tvb_vector_cost`, and `neoverse512tvb_tunings`.

## Control Flow
The file overrides only the SVE side of vector modeling, reusing Neoverse V1 scalar/Advsimd issue information and address/regmove tables. The final tune uses `SVE_128 | SVE_256` and enables avoid-predicate-RMW alongside modern Armv9 tune flags.

## Dependencies
Depends on `generic.h` plus donor symbols from `neoversev1.h` and `generic_armv9_a.h`.

## Integration Points
This is a bridge model between V1-like donors and more width-sensitive SVE tuning, influencing vectorizer profitability and codegen on relevant Neoverse implementations.

## Risks
The hybrid donor approach is convenient but easy to misalign: scalar/Advsimd assumptions come from V1 while SVE assumptions are custom. If either side changes independently, the combined model may become inconsistent.

## Test/Build Signals
Signals include codegen regressions for the corresponding tune target and vectorizer tests that differentiate 128/256-bit SVE behavior.
