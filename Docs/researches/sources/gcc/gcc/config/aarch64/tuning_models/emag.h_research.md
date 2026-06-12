# Research: sources/gcc/gcc/config/aarch64/tuning_models/emag.h

## Purpose
Defines the eMAG tuning profile largely by reusing X-Gene 1 donor tables while changing memmov costs, fusion, and autoprefetch behavior.

## Important APIs/Data Structures
Only `emag_tunings` is defined locally; it references `xgene1_extra_costs`, `xgene1_addrcost_table`, `xgene1_regmove_cost`, `xgene1_vector_cost`, `xgene1_approx_modes`, and `xgene1_prefetch_tune`.

## Control Flow
This is a pure wrapper initializer. It keeps `SVE_NOT_IMPLEMENTED`, sets issue rate 4, disables fusion, raises memmov costs, and turns the autoprefetcher model off.

## Dependencies
Depends on `generic.h` and donor symbols from `xgene1.h`.

## Integration Points
It is a derivative tune profile in the X-Gene family and relies on the shared donor tables for almost all non-wrapper behavior.

## Risks
Because it inherits nearly everything from X-Gene 1, it can easily become inaccurate if eMAG diverges materially. The wrapper shape also hides that donor coupling from casual readers.

## Test/Build Signals
Signals are codegen regressions for the eMAG tune target and aggregate compilation where donor symbols from `xgene1.h` must be available.
