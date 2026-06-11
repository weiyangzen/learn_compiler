# Research: sources/bpf-next/drivers/gpu/drm/radeon/trinity_dpm.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/trinity_dpm.c`
- Purpose: Trinity/Sumo-family Radeon DPM implementation. It parses BIOS power tables, builds software power states, programs SMU DPM tables/registers, and coordinates clock/power gating, thermal throttling, UVD/VCE clocks, NB P-states, and runtime state transitions.
- Important symbols/configuration: large hardcoded register sequences (`trinity_mgcg_shls_default`, `trinity_sysls_enable/disable`, `trinity_override_mgpg_sequences`) drive MGCG/LS/MGPG hardware setup; `trinity_power_info` flags (`enable_*`, `uvd_dpm`, `enable_bapm`) gate feature enablement; many setters write per-level SMU state table fields using `TRINITY_SIZEOF_DPM_STATE_TABLE`.
- Dependencies/integration: relies on AtomBIOS parsing/helpers (`radeon_atom_get_clock_dividers`, `atom_parse_data_header`), common R600/Sumo DPM helpers (`r600_calculate_u_and_p`, `sumo_*`), SMU messaging wrappers from `trinity_smc.c`, UVD/VCE clock helpers (`radeon_set_uvd_clocks`, `radeon_set_vce_clocks`, `vce_v1_0_enable_mgcg`), and Radeon IRQ/thermal infrastructure.
- Risks: heavy dependence on magic register sequences and BIOS tables; many routines silently return on divider-query failure; several comments/initializers mark unclear policy (`/* ??? */`, `/* XXX */`), suggesting incomplete reasoning around minimum voltage/sclk, thermal policy, and DCE interaction; `trinity_set_uvd_clock_before_set_eng_clock()` derives `current_ps` from `new_rps`, which looks suspicious and may defeat the intended old/new comparison.
- Study notes: trace lifecycle through `trinity_dpm_init()` -> `trinity_dpm_setup_asic()` -> `trinity_dpm_enable()` -> `trinity_dpm_set_power_state()`/`post_set_power_state()` -> `trinity_dpm_disable()`/`fini()`. The most important control points are state adjustment (`trinity_apply_state_adjust_rules`), per-level programming (`trinity_program_power_level`), and SMU enable/force/unforce paths.
