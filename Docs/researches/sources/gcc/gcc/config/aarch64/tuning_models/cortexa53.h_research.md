# Research: sources/gcc/gcc/config/aarch64/tuning_models/cortexa53.h

## Purpose
Defines the Cortex-A53 tuning profile with a custom regmove table and otherwise generic vector/branch behavior.

## Important APIs/Data Structures
Exports `cortexa53_regmove_cost` and `cortexa53_tunings`.

## Control Flow
The file is a straightforward `tune_params` initializer that keeps `SVE_NOT_IMPLEMENTED`, issue rate 2, generic vector costs, and a modest fusion set while biasing spills away from slow int/fp transfers.

## Dependencies
Depends on `generic.h` and external `cortexa53_extra_costs`.

## Integration Points
Used directly as a tune target and indirectly by `cortexa35.h`. Its flags influence general scalar heuristics more than elaborate vector scheduling.

## Risks
Since most behavior is inherited, model accuracy is limited by the generic donors. The regmove costs are the main local specialization and therefore high leverage for spill choices.

## Test/Build Signals
Signals include codegen regressions for the Cortex-A53 tune and compile coverage of small-core donor relationships.
