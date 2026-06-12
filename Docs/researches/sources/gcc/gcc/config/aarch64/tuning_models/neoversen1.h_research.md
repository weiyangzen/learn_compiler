# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversen1.h

## Purpose
Defines the Neoverse N1 tuning profile as a thin wrapper around generic Armv8-A and Cortex-A57 donor tables.

## Important APIs/Data Structures
Only `neoversen1_tunings` is defined locally, reusing `generic_armv8_a_addrcost_table`, `generic_regmove_cost`, `cortexa57_vector_cost`, and `generic_armv9a_prefetch_tune`.

## Control Flow
The file is a wrapper initializer with no local issue or vector tables. It sets `SVE_NOT_IMPLEMENTED`, issue rate 3, base tune flags, and modern function/loop alignment values.

## Dependencies
Depends on `generic.h` and donor symbols from `generic_armv8_a.h`, `cortexa57.h`, and `generic_armv9_a.h`.

## Integration Points
Acts as the N1 tune entry and as a donor reference point for later Neoverse-family profiles.

## Risks
The model is intentionally composite, so donor drift across Armv8-A, A57, and Armv9 prefetch helpers can move N1 behavior in nonobvious ways.

## Test/Build Signals
Signals are `-mcpu=neoversen1` codegen regressions and aggregate-include compilation with all donor headers available.
