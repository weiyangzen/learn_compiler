# Research: sources/bpf-next/drivers/gpu/drm/radeon/ci_dpm.c

Source group: `group-001774-3f22a5218c63`
Grouped report: `Docs/researches/groups/group-001774-3f22a5218c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ci_dpm.c`
- Purpose: main dynamic power management implementation for CIK-era Radeon GPUs in this subset. It builds SMC-resident DPM/thermal/power tables, parses VBIOS power states, programs memory timing and PCIe/SCLK/MCLK policies, and drives runtime state transitions through SMC messages and MMIO/SMC register writes.
- Important symbols/configuration:
  - ASIC-specific Powertune presets: `defaults_hawaii_xt`, `defaults_hawaii_pro`, `defaults_bonaire_xt`, `defaults_saturn_xt`.
  - DIDT programming table: `didt_config_ci[]`, consumed by `ci_program_pt_config_registers()`.
  - Core private accessors/state helpers: `ci_get_pi()`, `ci_get_ps()`, `ci_update_current_ps()`, `ci_update_requested_ps()`.
  - SMC control path: `ci_send_msg_to_smc*()`, `ci_start_dpm()`, `ci_stop_dpm()`, `ci_dpm_start_smc()`, `ci_dpm_stop_smc()`.
  - Table builders/uploaders: `ci_init_smc_table()`, `ci_populate_all_graphic_levels()`, `ci_populate_all_memory_levels()`, `ci_populate_smc_*_level()`, `ci_populate_pm_base()`, `ci_populate_initial_mc_reg_table()`.
  - Runtime transitions: `ci_dpm_enable()`, `ci_dpm_disable()`, `ci_dpm_set_power_state()`, `ci_dpm_force_performance_level()`.
  - Thermal/fan control: `ci_thermal_*`, `ci_fan_ctrl_*`, `ci_enable_power_containment()`, `ci_enable_smc_cac()`, `ci_enable_thermal_based_sclk_dpm()`.
  - VBIOS/PPLIB parsing: `ci_parse_power_table()`, `ci_parse_pplib_non_clock_info()`, `ci_parse_pplib_clock_info()`, `ci_get_vbios_boot_values()`.
- Dependencies:
  - Uses `struct ci_power_info` and related types from `ci_dpm.h`.
  - Depends heavily on AtomBIOS/PowerPlay data and helper APIs: `radeon_atom_*`, `r600_*`, `si_*`, `cik_*`, plus SMC SRAM helpers from `ci_smc.c`.
  - Relies on `SMU7_*` table layouts and extensive register/macro definitions from included Radeon/CIK headers.
- Integration role:
  - This is the policy layer above low-level SMC SRAM access. It translates parsed firmware/VBIOS state into SMU7 binary tables, uploads them, then toggles features in the correct order during init, late enable, disable, and per-state updates.
  - It also bridges display/video subsystems into DPM decisions: vblank gating, UVD/VCE enable masks, display-gap programming, PCIe performance requests, and memory timing changes.
- Risks / sharp edges visible in code:
  - `ci_populate_mvdd_value()` always returns `-EINVAL`, even after assigning a voltage; callers therefore cannot observe success. In `ci_populate_smc_acpi_level()` this forces `MinMvdd = 0`.
  - `ci_find_dpm_states_clocks_in_dpm_table()` contains `if (CISLAND_MINIMUM_ENGINE_CLOCK != CISLAND_MINIMUM_ENGINE_CLOCK)`, which is always false, so the non-OD SCLK table-update path is effectively dead here.
  - Many flows depend on counts and tables lining up exactly (`cac_leakage_table`, voltage dependencies, MC timing tables). Several checks exist, but mismatches still often degrade to generic `-EINVAL`.
  - `ci_populate_dw8()` reads `TdcWaterfallCtl` from SRAM, then overwrites the result with a preset unconditionally; the read currently acts only as an address/probe validation.
  - PCIe enable-mask upload is disabled under `#if 0`; runtime trimming computes a PCIe mask but does not upload it through the normal mask path.
  - A large amount of logic is ASIC/revision-specific and register-sensitive; special patching for `0x67B0/0x67B1` rev 0 suggests known hardware errata paths.
- Study notes:
  - Read top-down in this order: init path (`ci_dpm_init` -> `ci_dpm_enable`), SMC table construction (`ci_init_smc_table` and helpers), then runtime state switch (`ci_dpm_set_power_state`).
  - Keep three data domains separate: parsed VBIOS power states (`radeon_ps`/`ci_ps`), software DPM tables (`ci_dpm_table`), and SMC-resident binary tables (`SMU7_Discrete_*`).
  - Endianness matters: most SMC tables are written in big-endian field form before `ci_copy_bytes_to_smc()`.
  - Memory-clock handling is the most coupled area: it touches voltage dependencies, PLL calculation, stutter/strobe flags, MC register tables, and arb timing uploads.
