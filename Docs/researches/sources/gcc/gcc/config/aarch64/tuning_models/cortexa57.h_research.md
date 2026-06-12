# Research: sources/gcc/gcc/config/aarch64/tuning_models/cortexa57.h

## Purpose
Defines the Cortex-A57 tuning profile, including the extra tuning flag that enables the dedicated FMA steering pass in `cortex-a57-fma-steering.cc`.

## Important APIs/Data Structures
Exports `cortexa57_regmove_cost`, `cortexa57_advsimd_vector_cost`, `cortexa57_vector_cost`, and `cortexa57_tunings`.

## Control Flow
The file itself is declarative, but the notable control decision is `AARCH64_EXTRA_TUNE_RENAME_FMA_REGS` in `tune_flags`, which activates an RTL pass later in the pipeline. Otherwise it uses generic address/branch/prefetch policies and no SVE support.

## Dependencies
Depends on `generic.h`, external `cortexa57_extra_costs`, and the pass gate that inspects the extra tune flags.

## Integration Points
This header is directly coupled to `cortex-a57-fma-steering.cc` through `tune_flags`. It also donates vector and regmove tables to Cortex-A72 and Cortex-A73 wrappers.

## Risks
Any change to `tune_flags` affects pass-pipeline behavior, not just cost heuristics. Shared donor use by A72/A73 means adjustments here can ripple into those models too.

## Test/Build Signals
Strong signals are `-mcpu=cortex-a57` RTL dump tests showing the FMA steering pass gate, plus ordinary codegen and vector-cost regressions.
