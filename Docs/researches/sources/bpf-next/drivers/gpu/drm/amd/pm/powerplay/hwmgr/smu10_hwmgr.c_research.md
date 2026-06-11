# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.c

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.c`
- Purpose: Raven/SMU10 hardware manager implementation, wiring runtime DPM, sensor reads, power gating, fine-grain clock control, and PP-table integration into a `pp_hwmgr_func` vtable.
- Important symbols/config:
  - Entry point: `smu10_init_function_pointers()` binds `smu10_hwmgr_funcs` and legacy `pptable_funcs`.
  - Backend setup: `smu10_hwmgr_backend_init()` allocates `struct smu10_hwmgr`, populates clock tables from SMU (`smu10_populate_clock_table()`), seeds default platform caps/state.
  - SMU message wrappers: display/fabric/gfx clock setters, power profile selection, GFXOFF toggles, watermark upload, ASIC reset.
  - DPM/user-facing controls: `smu10_dpm_force_dpm_level()`, `smu10_force_clock_level()`, `smu10_emit_clock_levels()`, `smu10_set_fine_grain_clk_vol()`.
  - Sensors: `smu10_read_sensor()` plus thermal decode in `smu10_thermal_get_temperature()`.
- Dependencies: extensive SMU/ASIC register and firmware messaging stack (`smum_send_msg_*`, SMU table manager, SOC15 register macros), `processpptables.h`, `smu10_hwmgr.h`, `rv_ppsmc.h`, `soc15_common.h`.
- Integration role: consumes PP-table metadata for state enumeration, but largely uses live SMU tables/messages for clock-voltage policy; this is the runtime control plane for Raven-class APUs.
- Risks:
  - Many functions are stubs returning `0` (`construct_max_power_limits_table`, `construct_boot_state`, `apply_state_adjust_rules`, etc.), so behavior is intentionally partial.
  - Error unwinding in backend init is thin; failures after allocation can leak partially initialized state.
  - Units vary constantly: MHz, 10 KHz, KHz, and raw SMU message units all coexist. The code often converts by `/100`, `*100`, or `*10`; this is easy to misuse.
  - Several paths assume non-null dependency tables (`vdd_dep_on_fclk`, etc.) after population.
- Study notes: understand this file as an SMU message orchestrator first and a PP-table consumer second.
