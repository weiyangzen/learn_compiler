# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv6xxd.h

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv6xxd.h`
- Purpose: RV6xx power-management and related MMIO/indirect register definitions.
- Important symbols: `GENERAL_PWRMGT`, `MCLK_PWRMGT_CNTL`, `MPLL_FREQ_LEVEL_0`, `VID_RT`, `TARGET_AND_CURRENT_PROFILE_INDEX`, `VID_UPPER_GPIO_CNTL`, `CG_DISPLAY_GAP_CNTL`, `CG_THERMAL_CTRL`, `CG_SPLL_SPREAD_SPECTRUM_LOW`, `CG_MPLL_SPREAD_SPECTRUM`, `RAMCFG`, `SQM_RATIO`, `ARB_RFSH_RATE`, `LVTMA_DATA_SYNCHRONIZATION`, and the PCIe indirect register blocks.
- Dependencies: consumed by `rv6xx_dpm.c` through `RREG32*`/`WREG32*` accessors.
- Integration role: this header is the hardware-facing contract for RV6xx DPM register programming and status reads.
- Risks: bit positions differ from later families, so accidental cross-family reuse would misprogram hardware. The file also mixes normal, PCIe indirect, and PCIe-port indirect registers; callers must use the correct accessor family.
- Study notes: `TARGET_AND_CURRENT_PROFILE_INDEX` explains how current DPM level is decoded in debugfs/current-clock readers.
