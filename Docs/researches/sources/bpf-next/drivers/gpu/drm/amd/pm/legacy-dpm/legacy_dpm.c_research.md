# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.c

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.c`
- Purpose: generic legacy DPM support layer shared by older ASIC backends. It parses PowerPlay/extended BIOS tables, installs thermal metadata, chooses target power states, and orchestrates state transitions through backend `pp_funcs`.
- Important symbols/configuration: `amdgpu_parse_extended_power_table()` populates dynamic dependency tables for SCLK/MCLK/VCE/UVD/SAMU/ACP/CAC/PPM data; `amdgpu_add_thermal_controller()` detects internal/external thermal control; `amdgpu_dpm_pick_power_state()` selects a policy state; `amdgpu_dpm_change_power_state_locked()` drives pre/set/post callbacks; `amdgpu_dpm_thermal_work_handler()` handles interrupt-driven thermal fallback.
- Dependencies: AtomBIOS table layouts and offsets are parsed directly from the BIOS blob; relies on backend-installed `adev->powerplay.pp_funcs`; uses I2C and display helpers for thermal controller discovery and display-based policy decisions.
- Integration role: this is the backend-agnostic coordinator. KV-specific code plugs into it by providing `amd_pm_funcs`, while this file supplies the common policy engine and BIOS-table parsing that fills `adev->pm.dpm.dyn_state`.
- Risks: extensive raw pointer arithmetic into variable-version BIOS tables; version/size gates are manual and easy to get wrong; many heap allocations occur during parsing and rely on later cleanup; thermal and policy transitions assume backends correctly implement the callback set.
- Study notes: read this before KV bring-up if you need the provenance of `adev->pm.dpm.dyn_state.*` tables. The main runtime control path is `amdgpu_legacy_dpm_compute_clocks() -> amdgpu_dpm_change_power_state_locked()`.
