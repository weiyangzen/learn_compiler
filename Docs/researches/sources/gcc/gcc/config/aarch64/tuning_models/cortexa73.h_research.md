# Research: sources/gcc/gcc/config/aarch64/tuning_models/cortexa73.h

## Purpose
Defines the Cortex-A73 tuning model as another Cortex-A57-derived wrapper with a slightly different issue rate and fusion set.

## Important APIs/Data Structures
Declares only `cortexa73_tunings`, reusing `cortexa57_extra_costs`, `cortexa57_regmove_cost`, and `cortexa57_vector_cost`.

## Control Flow
The file is a single static initializer. It keeps generic vector/prefetch behavior via the donor tables, disables special tune flags, and sets issue rate 2 with an added `AARCH64_FUSE_ADRP_LDR`.

## Dependencies
Depends on `generic.h` and Cortex-A57 donor definitions.

## Integration Points
Participates in GCC tune selection as a lightweight wrapper profile rather than a distinct scheduling model.

## Risks
The same donor-coupling risk as `cortexa72.h` applies. Changes to A57 tables may unintentionally move A73 behavior.

## Test/Build Signals
Signals come from `-mcpu=cortex-a73` regressions and successful aggregate inclusion with the A57 donor objects.
