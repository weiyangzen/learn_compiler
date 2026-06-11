# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/fiji_ppsmc.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/fiji_ppsmc.h`
Purpose: larger legacy SMC ABI header for Fiji-era PowerPlay, with extensive message IDs, state flags, and fan/thermal constants.

Important symbols/configuration:
- Declares many `PPSMC_MSG_*` values for DPM forcing, power gating, thermal, BACO, logging, AVFS, I2C, and fan management.
- Defines state/system/extra flags such as `PPSMC_SWSTATE_FLAG_*`, `PPSMC_SYSTEMFLAG_*`, `PPSMC_DPM2FLAGS_*`.
- Includes the same result codes and fan control mode enums pattern as other generations.

Dependencies:
- Standalone packed ABI header.

Integration role:
- Like `cz_ppsmc.h`, this is not visibly consumed by the Vega20 subset, but it shows the cross-generation SMC RPC model PowerPlay evolved from.

Risks:
- High chance of confusion if mixed with newer SMU11 firmware interfaces because symbols are similar while message numbers and capabilities differ.
- ABI header is large and numeric; accidental reuse would be hard to diagnose.

Study notes:
- Compare with Vega20’s use of `PPSMC_MSG_*` names in `vega20_hwmgr.c`; the architectural pattern is the same even if the concrete header is elsewhere.
