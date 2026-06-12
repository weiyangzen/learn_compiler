# Research: sources/gcc/gcc/config/aarch64/tuning_models/fujitsu_monaka.h

## Purpose
Defines the Fujitsu Monaka tuning profile as a mostly generic Armv9-A model with a fixed `SVE_256` width and a few tuned top-level parameters.

## Important APIs/Data Structures
Declares `fujitsu_monaka_tunings`, referencing `generic_armv9_a_addrcost_table`, `generic_armv9_a_regmove_cost`, `generic_armv9_a_vector_cost`, and generic branch/approximation tables.

## Control Flow
This is a thin wrapper with no local cost tables. It narrows the otherwise scalable generic Armv9 assumptions to `SVE_256`, keeps issue rate 3, and enables matched vector throughput in tune flags.

## Dependencies
Depends on `generic.h`, `generic_armv9_a.h`, and external `cortexa76_extra_costs`.

## Integration Points
Serves as a Monaka-specific target selection that deliberately inherits most Armv9 generic behavior while pinning SVE width.

## Risks
The comment explicitly says the profile is copied from generic "for now", so under-modeling real Monaka behavior is an acknowledged risk. Width pinning helps, but other pipeline costs may still be generic placeholders.

## Test/Build Signals
Signals are compile/codegen tests for the Monaka tune target and any future performance regressions that show the generic donor model is no longer sufficient.
