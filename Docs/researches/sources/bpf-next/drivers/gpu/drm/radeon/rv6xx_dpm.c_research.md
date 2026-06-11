# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv6xx_dpm.c

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv6xx_dpm.c`
- Purpose: RV6xx dynamic power management backend that directly programs hardware power levels, clock stepping tables, voltage/backbias state, PCIe behavior, spread spectrum, and BIOS-derived power states without the RV7xx SMC flow.
- Important symbols: `rv6xx_get_ps()`/`rv6xx_get_pi()` expose private state; `rv6xx_generate_steps()` and related helpers build SCLK transition tables; `rv6xx_program_*` functions fill per-level clock/voltage/timing registers; `rv6xx_dpm_enable()`, `rv6xx_dpm_disable()`, `rv6xx_dpm_set_power_state()`, `rv6xx_dpm_init()` are the main lifecycle hooks; `rv6xx_parse_power_table()` converts ATOM PowerPlay data into `radeon_ps` entries.
- Dependencies: heavy use of `r600_*` helpers, ATOM BIOS clock/voltage queries, MMIO macros from `rv6xxd.h`, and generic Radeon DPM state in `rdev->pm.dpm`. Debug output depends on `seq_file`.
- Integration role: this is the RV6xx-family DPM implementation plugged into the wider Radeon PM framework. It consumes BIOS power tables, fills `ps_priv`/`dpm.priv`, updates UVD clocks around engine-clock changes, and programs hardware thresholds/indices consumed by the generic R600 power-level machinery.
- Risks: there are likely correctness bugs visible in this file alone. In `rv6xx_calculate_voltage_stepping_parameters()`, the final `else` assigns `medium_vddc_index` instead of `low_vddc_index`. In `rv6xx_dpm_init()`, the `ret` tests around `radeon_atom_get_clock_dividers()` appear inverted and may use `dividers` on failure. Several helpers ignore return values from lower-level programming calls, so invalid divider/voltage inputs may silently degrade setup.
- Study notes: unlike RV770, the transition logic here is explicit and stepwise: drop to safe voltage/gen1/backbias, generate intermediate SCLK entries, switch levels, then rebuild the steady-state stepping table.
