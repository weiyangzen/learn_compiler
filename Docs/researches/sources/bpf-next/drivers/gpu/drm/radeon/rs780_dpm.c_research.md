# Research: sources/bpf-next/drivers/gpu/drm/radeon/rs780_dpm.c

Source group: `group-001793-1815ed217bec`
Grouped report: `Docs/researches/groups/group-001793-1815ed217bec_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rs780_dpm.c`
- Purpose: dynamic power-management implementation for RS780/RS880 integrated GPUs. It parses ATOM PowerPlay/system-info tables, initializes FVTHROT-based clock/voltage scaling, switches power states, exposes debugfs reporting, and reports current/requested clocks for the DPM core.
- Important symbols: `rs780_dpm_enable/disable/set_power_state/init/fini`, `rs780_initialize_dpm_parameters`, `rs780_voltage_scaling_init`, `rs780_set_engine_clock_scaling`, `rs780_force_voltage`, `rs780_force_fbdiv`, `rs780_parse_power_table`, `rs780_dpm_force_performance_level`, `rs780_dpm_get_current_sclk`.
- Dependencies/integration: depends on shared R600 DPM helpers (`r600_*`), ATOM BIOS parsing (`atom_parse_data_header`, PowerPlay tables), UVD clock control (`radeon_set_uvd_clocks`), and `rs780d.h` register definitions. It stores per-device state in `rdev->pm.dpm.priv` and per-power-state private data in `rps->ps_priv`.
- Risks: the code uses many hardcoded FVTHROT programming defaults and device-ID conditionals, so hardware-specific behavior is brittle. `rs780_parse_pplib_non_clock_info()` is passed `ucNonClockSize` as a “table_rev” selector, so VCLK/DCLK decoding is keyed off entry size rather than an explicit revision field. `rs780_parse_power_table()` uses `if (power_info->pplib.ucStateEntrySize - 1)`, which is an odd/non-obvious guard.
- Study notes: the state switch order is deliberate: raise voltage first if needed, adjust engine-clock scaling, re-enable voltage scaling, then update UVD clocks before or after depending on whether engine clocks are decreasing or increasing. Current SCLK is inferred from `FVTHROT_STATUS_REG0` plus SPLL divider fields rather than from a dedicated firmware state readback.
