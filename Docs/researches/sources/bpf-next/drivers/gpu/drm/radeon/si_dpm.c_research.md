# Research: sources/bpf-next/drivers/gpu/drm/radeon/si_dpm.c

Source group: `group-001797-8e9ccbf2c39f`
Grouped report: `Docs/researches/groups/group-001797-8e9ccbf2c39f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si_dpm.c`
- Purpose: Southern Islands Radeon DPM implementation. It selects ASIC-specific PowerTune/CAC/DTE profiles, parses BIOS power states, converts them into SMC state tables, programs memory/clock/thermal settings, and drives runtime power-state transitions.
- Important symbols/configuration: the large `cac_weights_*`, `lcac_*`, `powertune_data_*`, and `dte_data_*` tables are the policy core; `si_power_info` is the per-device anchor via `si_get_pi()`. Key orchestration functions are `si_initialize_powertune_defaults()`, `si_apply_state_adjust_rules()`, `si_init_smc_table()`, `si_convert_power_state_to_smc()`, `si_dpm_enable()`, `si_dpm_set_power_state()`, and `si_dpm_disable()`.
- Dependencies: heavily coupled to AtomBIOS helpers (`radeon_atom_*`), legacy power layers (`rv770`, `evergreen`, `ni_dpm`, `r600_dpm`), SMC transport/helpers (`si_copy_bytes_to_smc`, `si_send_msg_to_smc`, SRAM offsets from firmware headers), register macros from `sid.h`/related headers, PCI IDs, ACPI PCIe performance requests, and VCE/UVD hooks.
- Integration role: this is the policy/control layer above `si_smc.c`. It translates BIOS/driver policy into hardware-visible SMC tables, register programming, fan tables, CAC/DTE/leakage LUTs, MC timing tables, and ordered enable/disable/state-switch sequences.
- Risks: many behaviors are selected by hardcoded PCI device/revision switches, so wrong ID matching changes thermal/power policy; SMC structures require explicit big-endian packing, making partial-field mistakes easy; state-switch ordering is fragile (`disable ULV/CAC/power containment -> halt SMC -> upload tables -> resume -> re-enable features`); leakage and dependency tables are patched in place, so bad BIOS data can cascade into invalid voltages/clocks.
- Study notes: read this by subsystem, not top-to-bottom: 1. static ASIC tables, 2. leakage/CAC/DTE math, 3. BIOS power-state parsing, 4. SMC table population, 5. runtime transition path. The most important execution path is `si_dpm_init()` -> `si_dpm_enable()` for setup and `si_dpm_set_power_state()` for live switching.
