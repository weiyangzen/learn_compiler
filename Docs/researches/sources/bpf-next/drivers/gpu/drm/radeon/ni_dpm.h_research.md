# Research: sources/bpf-next/drivers/gpu/drm/radeon/ni_dpm.h

Source group: `group-001780-1e637ddb1b6a`
Grouped report: `Docs/researches/groups/group-001780-1e637ddb1b6a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ni_dpm.h`
- Purpose: private schema for NI DPM state, CAC configuration, MC register tables, and helper prototypes shared by NI power-management code.
- Important symbols/configuration: `struct ni_clock_registers` snapshots PLL/MCLK registers; `struct ni_mc_reg_entry` and `struct ni_mc_reg_table` model memory-controller timing tables; `struct ni_leakage_coeffients`, `struct ni_cac_data`, and `struct ni_cac_weights` define leakage/CAC inputs; `struct ni_ps` carries NI-specific performance levels; `struct ni_power_info` is the central per-device DPM private object.
- Layout coupling: `struct ni_power_info` explicitly requires `struct evergreen_power_info eg` to be first, so code can upcast/shared-access common Evergreen power fields. It also embeds scratch SMC tables (`smc_mc_reg_table`, `smc_statetable`) and cached `current_ps`/`requested_ps`.
- Constants: `NISLANDS_*_ARB_INDEX` identify SRAM memory-timing slots; `NISLANDS_DPM2_*` constants tune TDP-safe limit percentages, pulse-skip behavior, and SQ ramping parameters.
- Dependencies: extends types from `cypress_dpm.h`, `btc_dpm.h`, and `nislands_smc.h`; it also depends on `rv7xx_pl` and Radeon PM structures transitively.
- Integration role: this header is the contract between table-building code in `ni_dpm.c` and the rest of the Radeon PM layer.
- Risks: many fields are tightly sized to firmware ABI limits (`SMC_NISLANDS_*`, `MAX_AC_TIMING_ENTRIES`, `NISLANDS_MAX_SMC_PERFORMANCE_LEVELS_PER_SWSTATE`), so structure or count mismatches would break SMC communication rather than fail gracefully.
- Study notes: `ni_power_info` and `ni_ps` are the two key structures to understand before reading `ni_dpm.c`.
