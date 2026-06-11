# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/smu_v12_0.c

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/smu_v12_0.c`
- Purpose: common SMU12 support layer used by Renoir-class ASIC code. It covers firmware-status checks, SDMA/GFX CGPG/GFXOFF control, SMC table teardown/default table push, mode2 reset, generic soft frequency limiting, driver table address programming, boot clock extraction from ATOM BIOS, and message-control initialization.
- Important symbols: `smu_v12_0_check_fw_status`, `smu_v12_0_powergate_sdma`, `smu_v12_0_set_gfx_cgpg`, `smu_v12_0_get_gfxoff_status`, `smu_v12_0_gfx_off_control`, `smu_v12_0_fini_smc_tables`, `smu_v12_0_set_soft_freq_limited_range`, `smu_v12_0_get_vbios_bootup_values`, `smu_v12_0_init_msg_ctl`.
- Configuration and hardware coupling: uses SMU12 MP/SMUIO register definitions and a hardcoded `smnMP1_FIRMWARE_FLAGS`; explicitly `#undef mmPWR_MISC_CNTL_STATUS` because some SMU12 ASICs use older offset tables.
- Dependencies: ATOM BIOS command/data-table helpers, AMDGPU register macros, `smu_cmn` messaging and table-update helpers.
- Integration role: shared backend beneath `renoir_ppt.c`; its functions are directly inserted into the Renoir `pptable_funcs` table.
- Risks: DPM limit handling is clock-type specific and only covers GFX/FCLK/UCLK/SOCCLK/VCLK; automatic-mode flag is accepted but not used; boot-clock probing ignores return values from several ATOM queries after the main firmware table parse succeeds.
- Study notes: this file is much smaller than `smu_v11_0.c`; it is a thin common substrate, with most policy logic pushed into `renoir_ppt.c`.
