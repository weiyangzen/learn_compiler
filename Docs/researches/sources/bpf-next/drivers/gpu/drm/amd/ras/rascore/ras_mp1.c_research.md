# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1.c`
Purpose: MP1 abstraction layer selecting bank-query/dump handlers by MP1 IP version and wiring system hooks. Important symbols: `ras_mp1_hw_init`, `ras_mp1_get_bank_count`, `ras_mp1_dump_bank`; depends on `config->mp1_cfg.mp1_sys_fn` and versioned ops such as `mp1_ras_func_v13_0`; integration role is the common entry point for ACA/UMC-style MCA bank discovery; risk: only a small version set is supported and all functionality hard-fails if sys hooks are absent.
