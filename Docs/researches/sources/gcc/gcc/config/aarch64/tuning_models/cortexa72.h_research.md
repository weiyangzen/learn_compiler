# Research: sources/gcc/gcc/config/aarch64/tuning_models/cortexa72.h

## Purpose
Defines the Cortex-A72 tuning profile as a wrapper over Cortex-A57 donor tables with a different issue rate and no FMA-renaming tune flag.

## Important APIs/Data Structures
Only `cortexa72_tunings` is declared locally. It reuses `cortexa57_extra_costs`, `cortexa57_regmove_cost`, and `cortexa57_vector_cost`.

## Control Flow
No local tables or callbacks exist. The initializer disables special tune flags, keeps generic prefetch policy, and sets issue rate 3 with a moderate fusion set.

## Dependencies
Depends on `generic.h` plus donor symbols from the Cortex-A57 model.

## Integration Points
This profile is another thin wrapper in the tuning hierarchy, selected via CPU/tune tables and relying on shared donor objects for most heuristics.

## Risks
Inherited behavior is convenient but couples A72 tightly to A57 assumptions. If donor tables move for A57-specific reasons, A72 changes too.

## Test/Build Signals
Signals are aggregate compilation with donor symbols present and A72-specific codegen regressions.
