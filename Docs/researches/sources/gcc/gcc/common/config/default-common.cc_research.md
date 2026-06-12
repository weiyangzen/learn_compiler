# Research: sources/gcc/gcc/common/config/default-common.cc

## Purpose
This file is the fallback implementation that instantiates `targetm_common` with no target-specific overrides.

## Important APIs/Data Structures
The key exported object is `struct gcc_targetm_common targetm_common = TARGETM_COMMON_INITIALIZER;`.

## Control Flow
There is no runtime control flow. The file exists to bind together the common hook defaults for targets that do not need extra per-target common logic.

## Dependencies
It depends on `common-target.h` and `common-target-def.h`, and the comments explicitly avoid `tm.h`/`tm_p.h` to keep this fallback free of target-OS or target-architecture macro entanglement.

## Integration Points
Targets can use this as the complete definition of their common hook table, or as a model for how to split hook overrides into a dedicated `tm_common.h` if needed.

## Risks
The main risk is assuming default hooks are sufficient when a target actually needs an override; in that case silent inheritance from this file can produce incorrect defaults.

## Test/Build Signals
The signal is straightforward: targets that rely on the default common initializer should compile and link without requiring extra hook definitions.
