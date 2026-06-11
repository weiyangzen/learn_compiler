# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.h

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.h`
- Purpose: exports the power-state manager API used by the rest of powerplay hwmgr.
- Important symbols: init/fini (`psm_init_power_state_table`, `psm_fini_power_state_table`), preset selectors (`psm_set_boot_states`, `psm_set_performance_states`), user label lookup, and dynamic adjustment entrypoint.
- Dependencies/integration: includes `hwmgr.h`, so the interface is intentionally centered on `struct pp_hwmgr`, `struct pp_power_state`, and `enum PP_StateUILabel`.
- Risks/study notes: the header is a thin façade only; nearly all semantics live in `pp_psm.c` and external `hwmgr` callbacks, so callers need to understand those contracts.
