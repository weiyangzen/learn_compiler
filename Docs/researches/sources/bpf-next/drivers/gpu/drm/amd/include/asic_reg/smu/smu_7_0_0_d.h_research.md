# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_0_d.h

Source group: `group-001540-1243e0089803`
Grouped report: `Docs/researches/groups/group-001540-1243e0089803_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_0_d.h`
Purpose: register-address header for a newer SMU/SMC generation (7.0.0), with a much broader surface than the SMU 6.0 file. It enumerates MMIO and indexed register constants for clocks, SMC messaging, DPM tables, fuses, telemetry, power status, and LCAC blocks.

Important symbols/configuration: notable groups include:
- SMC/GCK/SMU indirect ports and mailboxes: `mmGCK*_GCK_SMC_IND_*`, `mmSMC_IND_*`, `mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, `mmSMC_MSG_ARG_*`.
- Clock/PLL programming: `ixCG_*CLK*`, `ixCG_SPLL_FUNC_CNTL*`, `ixSPLL_CNTL_MODE`, `ixMPLL_BYPASSCLK_SEL`, `ixCG_CLKPIN_CNTL*`.
- Power/DPM state tables: very large `ixDPM_TABLE_*`, `ixSOFT_REGISTERS_TABLE_*`, `ixSMU_LCLK_DPM_STATE_*`, `ixPM_FUSES_*`, `ixSMU_PM_STATUS_*`.
- Thermal/power telemetry and configuration: `ixCG_THERMAL_*`, `ixGENERAL_PWRMGT`, `ixSCLK_PWRMGT_CNTL`, `ixFEATURE_STATUS`, `ixPACKAGE_POWER`, `ixGPU_POWER`, `ixTDC_STATUS`, `ixBAPM_*`.

Dependencies and integration role: this file is an address manifest for ASIC-specific power-management code, firmware interface code, and debugging/telemetry readers. The large numbered table regions imply consumers often iterate over contiguous register banks rather than referencing only one-off names. It also exposes multiple logical front doors into the SMC/SMU, so higher-level code likely chooses between direct MMIO mailboxes and indirect indexed access.

Risks: the file mixes several naming domains (`mm`, `ix`, `GCK`, `SMC`, `SMU`) and multiple replicated ports (`0`..`11` or `0`..`127`), so accessor selection and off-by-one mistakes are easy. There are many aliases with the same numeric value under different names, which is useful for different IP blocks but dangerous if code assumes isolation. Because these are generation-specific constants, accidental reuse in SMU 6.x code would be catastrophic but compile-clean.

Study notes: the structure is more informative than the individual values. The dense sequential tables (`ixDPM_TABLE_*`, `ixPM_FUSES_*`, `ixSMU_PM_STATUS_*`) indicate firmware-facing memory/register windows, while the sparse `ixCG_*` and `ixGENERAL_PWRMGT` entries mark direct control/status registers. For analysis, separate “mailbox/indirect access,” “clock control,” and “telemetry/table window” paths first.
