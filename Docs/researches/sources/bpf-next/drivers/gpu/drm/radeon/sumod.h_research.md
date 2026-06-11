# Research: sources/bpf-next/drivers/gpu/drm/radeon/sumod.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/sumod.h`
- Purpose: Sumo-specific power-management and SMU/RCU register definitions used by `sumo_dpm.c` and `sumo_smc.c`.
- Important symbols: RCU power-gating/boost/M3 arbiter registers; MMIO blocks for SCLK/DCLK/VCLK/DPM control; state index fields in `TARGET_AND_CURRENT_PROFILE_INDEX`; deep-sleep, voltage, thermal, and BSP/AT programming fields.
- Dependencies: pure macro header; consumers need MMIO helpers like `RREG32`, `WREG32`, `RREG32_RCU`, `WREG32_RCU`.
- Integration role: hardware vocabulary for the Sumo DPM implementation, analogous to `sid.h` but much narrower and platform-specific.
- Risks: overlapping definitions reflect indexed or aliased hardware windows, e.g. `RCU_PWR_GATING_CNTL_5`/`MCU_M3ARB_INDEX` and `RCU_GPU_BOOST_DISABLE`/`MCU_M3ARB_PARAMS`; misuse of those aliases would target the wrong functional block.
- Study notes: pair this with the call sites in `sumo_dpm.c` and `sumo_smc.c`; the macros become much clearer when traced from actual programming sequences.
