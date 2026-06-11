# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/cnqf.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/cnqf.c`
- Purpose: dynamic slider/CnQF policy engine that adjusts platform thermals for AC/DC and four modes (Quiet/Balance/Performance/Turbo) using BIOS-provided timing/power-floor tables.
- Key symbols/config: global `config_store`; `amd_pmf_load_defaults_cnqf()` loads `apmf_dyn_slider_output` for AC and/or DC, populates `mode_set` and `trans_param`; sysfs toggle `cnqf_enable` controls whether the engine is active.
- Dependencies/integration: uses PMF core metrics sampling, `amd_pmf_get_power_source()`, platform profile state, and `amd_pmf_send_cmd()`/`apmf_update_fan_idx()` to apply limits.
- Risks/study notes: only acts when platform profile is balanced, otherwise it defers to manual user profile selection; per-source config is stored for both AC and DC; transition logic accumulates total power over time windows rather than simple instantaneous readings.
