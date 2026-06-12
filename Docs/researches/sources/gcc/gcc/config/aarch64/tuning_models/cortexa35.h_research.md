# Research: sources/gcc/gcc/config/aarch64/tuning_models/cortexa35.h

## Purpose
Defines the Cortex-A35 tuning profile mostly by reusing Cortex-A53 and generic donor tables with lower issue bandwidth.

## Important APIs/Data Structures
The only new object is `cortexa35_tunings`, which references `cortexa53_extra_costs`, `cortexa53_regmove_cost`, and generic tables.

## Control Flow
No local algorithm exists. The initializer selects `SVE_NOT_IMPLEMENTED`, issue rate 1, a small fusion set, and generic prefetch/vector policies suitable for a small in-order core.

## Dependencies
Depends on `generic.h`, `cortexa53.h`, and shared AArch64 tuning structures.

## Integration Points
This profile is a small-core derivative in the Cortex-A53 family and is selected through the CPU/tune tables rather than by any local scheduling callback.

## Risks
Its heavy reuse of Cortex-A53 assumptions is intentional but can hide divergence between A35 and A53. Because the file is only a wrapper, silent donor changes affect it automatically.

## Test/Build Signals
Signals come from `-mcpu=cortex-a35` regressions and from aggregate compilation where both generic and Cortex-A53 donor symbols must be visible.
