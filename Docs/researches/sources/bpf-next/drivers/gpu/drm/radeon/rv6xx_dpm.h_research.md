# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv6xx_dpm.h

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv6xx_dpm.h`
- Purpose: private data model for RV6xx DPM.
- Important symbols: `struct rv6xx_sclk_stepping` models one synthesized engine-clock step; `struct rv6xx_pm_hw_state` stores per-level SCLK/MCLK/VDDC/backbias/PCIe-gen2 settings plus selected indices and activity thresholds; `struct rv6xx_power_info` is the top-level runtime state hung off `rdev->pm.dpm.priv`; `struct rv6xx_pl` and `struct rv6xx_ps` hold low/medium/high BIOS power levels.
- Dependencies: sized by `R600_PM_*` constants from `r600_dpm.h`; used as `ps_priv` behind generic `struct radeon_ps`.
- Integration role: defines the ABI between `rv6xx_dpm.c`’s parser/programmer code and the generic Radeon DPM containers.
- Risks: structure layout is tightly coupled to hard-coded three-level assumptions and fixed array counts; changes in generic PM constants would ripple here.
- Study notes: only low/medium/high power levels are represented, with UVD defaults defined as `RV6XX_DEFAULT_VCLK_FREQ` and `RV6XX_DEFAULT_DCLK_FREQ`.
