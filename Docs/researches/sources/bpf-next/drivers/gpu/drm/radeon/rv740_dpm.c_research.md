# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv740_dpm.c

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv740_dpm.c`
- Purpose: RV740-specific DPM helpers, mainly for SMC serialization of clocks and RV740/GDDR5 memory behaviors.
- Important symbols: `rv740_get_decoded_reference_divider()` maps encoded refdiv values; `dll_speed_table` plus `rv740_get_dll_speed()` choose DLL settings from memory rate; `rv740_populate_sclk_value()` and `rv740_populate_mclk_value()` build SMC PLL images; `rv740_read_clock_registers()` snapshots runtime values; `rv740_populate_smc_acpi_state()` builds the ACPI state; `rv740_enable_mclk_spread_spectrum()` and `rv740_get_mclk_frequency_ratio()` expose RV740-only controls used elsewhere.
- Dependencies: uses `rv770_get_pi()`, ATOM divider/SS info, RV740 register macros, and RV770 SMC structure types.
- Integration role: selected from `rv770_dpm.c` for `CHIP_RV740` when constructing or toggling SMC-managed states.
- Risks: invalid encoded reference dividers produce an error path that aborts MCLK serialization. The GDDR5/non-GDDR5 DLL-speed logic is table-driven and hard-coded, so bad thresholds would directly affect memory stability.
- Study notes: RV740 differs materially from RV730/RV770 by exposing separate AD/DQ MPLL programming and explicit DLL-speed selection.
