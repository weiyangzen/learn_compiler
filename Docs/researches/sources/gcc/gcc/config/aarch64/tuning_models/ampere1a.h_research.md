# Research: sources/gcc/gcc/config/aarch64/tuning_models/ampere1a.h

## Purpose
Defines the Ampere-1A tuning profile as a thin wrapper over shared generic and Ampere-1 donor tables.

## Important APIs/Data Structures
The only new object is `ampere1a_tunings`, which points at `ampere1a_extra_costs`, `ampere1_vector_cost`, and `ampere1_prefetch_tune` while otherwise reusing generic defaults.

## Control Flow
This is a pure `tune_params` wrapper: no local cost tables or callbacks are defined. The initializer changes issue rate, fusion set, and tune flags compared with the base `ampere1` profile.

## Dependencies
Depends on `generic.h` plus symbols defined in other tuning headers, especially `ampere1_vector_cost` and `ampere1_prefetch_tune`.

## Integration Points
It extends the Ampere family without duplicating the shared vector and prefetch tables. Backend tuning selection resolves this profile through the core-definition tables.

## Risks
Because it imports tables from another header without including that header directly here, build ordering and aggregate inclusion context matter. Semantically, inherited vector costs may become stale if 1A diverges from plain Ampere-1.

## Test/Build Signals
Signals are successful compilation in the aggregate tuning include context and codegen regressions for the Ampere-1A tune target.
