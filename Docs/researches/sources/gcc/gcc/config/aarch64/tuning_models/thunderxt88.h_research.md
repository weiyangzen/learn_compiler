# Research: sources/gcc/gcc/config/aarch64/tuning_models/thunderxt88.h

## Purpose
Defines the ThunderX T88 tuning profile as a thin ThunderX-derived wrapper with a different prefetch configuration.

## Important APIs/Data Structures
Exports `thunderxt88_prefetch_tune` and `thunderxt88_tunings`, while reusing `thunderx_extra_costs`, `thunderx_regmove_cost`, and `thunderx_vector_cost`.

## Control Flow
This is a wrapper initializer: no local vector or scheduling logic is added. The main change is the prefetch tuning and default optimization level for that prefetch policy.

## Dependencies
Depends on `generic.h`, `thunderx.h`, and shared donor symbols from ThunderX.

## Integration Points
Acts as a derivative member of the ThunderX family, selected through the tune tables but otherwise inheriting most base behavior.

## Risks
Heavy donor reuse means any ThunderX model changes affect T88 automatically. If the real core diverges in more than prefetch behavior, the wrapper can become misleading.

## Test/Build Signals
Signals are compilation in the donor include context and codegen regressions for the T88 tune target.
