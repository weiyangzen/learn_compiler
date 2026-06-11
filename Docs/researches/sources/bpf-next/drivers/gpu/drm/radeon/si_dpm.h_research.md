# Research: sources/bpf-next/drivers/gpu/drm/radeon/si_dpm.h

Source group: `group-001797-8e9ccbf2c39f`
Grouped report: `Docs/researches/groups/group-001797-8e9ccbf2c39f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si_dpm.h`
- Purpose: SI-specific DPM private definitions shared by the implementation. It defines the private state container, PowerTune/DTE data models, MC register table model, ULV state, leakage-index mapping, and tuning constants used to build SMC tables.
- Important symbols/configuration: `struct si_power_info` is the central private object embedded behind `rdev->pm.dpm.priv`; `struct si_powertune_data`, `struct si_dyn_powertune_data`, and `struct si_dte_data` describe CAC/DTE policy; `struct si_mc_reg_table` models per-MCLK memory-register programming; `SISLANDS_*` constants define slot indexes, DPM2 tuning parameters, ULV defaults, and leakage-index encoding.
- Dependencies: includes `ni_dpm.h` for inherited power-management structures and `sislands_smc.h` for firmware-visible SMC table/layout types like `SISLANDS_SMC_STATETABLE` and MC register address structures.
- Integration role: this header is the contract between the SI policy code and the rest of the Radeon DPM stack. It binds driver-only state to SMC ABI types and gives `si_dpm.c` the layout needed to populate firmware tables correctly.
- Risks: structure fields mirror firmware/register expectations, so layout/type changes are ABI-sensitive; many limits are compile-time constants (`SISLANDS_MAX_HARDWARE_POWERLEVELS`, leakage counts, MC table slots), so callers must trim or validate data before populating tables.
- Study notes: start with `si_power_info`; it shows almost every moving part the `.c` file manages: SMC offsets, voltage tables, CAC/DTE state, ULV, PCIe policy, and fan control.
