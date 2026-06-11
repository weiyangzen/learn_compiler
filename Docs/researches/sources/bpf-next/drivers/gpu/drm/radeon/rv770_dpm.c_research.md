# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv770_dpm.c

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_dpm.c`
- Purpose: main RV7xx DPM implementation using an SMC-resident state table and firmware messages. It parses ATOM PowerPlay data, constructs SMC states, manages voltage/MVDD/backbias/thermal/PCIe/spread-spectrum features, and switches runtime power states.
- Important symbols: `rv770_get_ps()`/`rv770_get_pi()`/`evergreen_get_pi()` expose private state; `rv770_convert_power_level_to_smc()` and `rv770_convert_power_state_to_smc()` serialize BIOS states; `rv770_init_smc_table()`, `rv770_upload_sw_state()`, `rv770_upload_firmware()` drive SMC setup; `rv770_dpm_enable()`, `rv770_dpm_disable()`, `rv770_dpm_set_power_state()`, `rv770_dpm_init()` are the lifecycle hooks; `rv7xx_parse_power_table()` ingests ATOM PowerPlay tables; family dispatches call into `rv730_dpm.c` and `rv740_dpm.c`.
- Dependencies: extensive use of ATOM BIOS clock/voltage/memory helpers, SMC SRAM/message helpers, R600 generic DPM support, register headers for multiple families, and UVD clock helpers from `rv770.c`.
- Integration role: this is the central DPM backend for RV770/RV730/RV710/RV740. It owns `rdev->pm.dpm.priv`, programs the SMC table layout, toggles thermal interrupt support, and bridges generic Radeon PM requests into family-specific SMC state changes.
- Risks: large cross-family branching surface. `rv7xx_parse_pplib_non_clock_info()` uses `ucNonClockSize` as a version gate for deciding whether `ulVCLK/ulDCLK` are valid, which is an unusual proxy for table revision. Many features default on (`gfx_clock_gating`, `mg_clock_gating`, `dynamic_pcie_gen2`, `ulps` flag, thermal protection) and rely on later checks rather than conservative enablement.
- Study notes: compared with `rv6xx_dpm.c`, the state switch path here is much higher-level: halt SMC, upload new SW state, optionally retime memory/ODT, resume SMC, and send a switch message. The helper files mostly exist to synthesize correct per-family PLL register images for that SMC table.
