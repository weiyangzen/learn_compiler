# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.h

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.h`
- Purpose: Aldebaran-specific header for power-play/DPM table shapes used by the SMU13 power management path.
- Important symbols: `ALDEBARAN_UMD_PSTATE_*` hardcode default UMD pstate levels; `MAX_DPM_NUMBER` and `ALDEBARAN_MAX_PCIE_CONF` bound table sizes; `aldebaran_dpm_level`, `aldebaran_dpm_state`, `aldebaran_single_dpm_table`, `aldebaran_pcie_table`, and `aldebaran_dpm_table` define the in-memory layout the driver uses for clock/PCIe state tracking.
- Dependencies: relies on kernel scalar types and `bool`; exports `aldebaran_set_ppt_funcs(struct smu_context *smu)` for the runtime function-table hookup.
- Integration role: this is a data-contract header for Aldebaran PPT/DPM handling, not logic; other C files populate these structures and install Aldebaran-specific `ppt_funcs`.
- Risks/study notes: fixed-size arrays mean callers must respect hardware-reported counts; `soft_*` vs `hard_*` levels are split explicitly in `aldebaran_dpm_state`; only two PCIe configurations are modeled here, so any broader firmware capability would need translation elsewhere.
