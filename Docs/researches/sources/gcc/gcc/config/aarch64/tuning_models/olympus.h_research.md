# Research: sources/gcc/gcc/config/aarch64/tuning_models/olympus.h

## Purpose
Defines the NVIDIA Olympus tuning model, including a substantial dispatch-constraint scheduler callback that models multiple execution-pipeline families and multi-op instruction slot accounting.

## Important APIs/Data Structures
Important exports are Olympus-specific regmove/vector/prefetch tables, scalar/Advsimd/SVE issue descriptors, enum `olympus_dispatch_constraint_type`, `olympus_dispatch_max_slots`, `olympus_dispatch_constraint_callback`, `olympus_dispatch_constraint_info`, and `olympus_tunings`.

## Control Flow
Beyond static cost initialization, `olympus_dispatch_constraint_callback` examines machine attributes like `get_attr_olympus_dispatch`, `get_attr_type`, and `get_attr_sve_type` to build slot constraints across branch, memory, scalar-address, and multiple vector-pipeline groups. It special-cases multi-register loads/stores, gathers/scatters, and compound instructions when computing total slots. `olympus_tunings` then enables `AARCH64_EXTRA_TUNE_DISPATCH_SCHED` and attaches the callback configuration.

## Dependencies
Depends on `generic.h`, `vec.h`, `../aarch64-sched-dispatch.h`, generated machine attributes, and external `cortexa76_extra_costs`.

## Integration Points
This is one of the strongest scheduler integrations in the work item: the vectorizer uses its cost tables, and the instruction scheduler consumes its dispatch constraint callback to reason about pipeline pressure.

## Risks
The callback is complex and highly attribute-sensitive, so backend attribute churn or hardware-model mistakes can produce subtle scheduling regressions. Because total-slot accounting sometimes intentionally ignores subset pipelines, the logic is also easy to misunderstand and break during refactors.

## Test/Build Signals
Strong signals are Olympus-specific scheduler regressions, compile coverage of the callback logic, and tests that validate issue-slot accounting for multi-register loads/stores and SVE gather/scatter forms.
