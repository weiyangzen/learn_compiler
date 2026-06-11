# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.c

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.c`
- Purpose: implements the power-state manager lifecycle and state switching logic for `pp_hwmgr`: table init/free, boot/performance state selection, user label lookup, and dynamic adjustment.
- Important symbols: `psm_init_power_state_table()` allocates a variable-sized power-state array using `get_num_of_pp_table_entries`, `get_power_state_size`, and `get_pp_table_entry`; `psm_set_boot_states()`, `psm_set_performance_states()`, and `psm_set_user_performance_state()` choose states by classification/UI label; `psm_adjust_power_state_dynamic()` coordinates display updates, DPM forcing, and workload-based power-profile mode changes.
- Dependencies/integration: tightly coupled to `struct pp_hwmgr`, `hwmgr->hwmgr_func` callbacks, `struct pp_power_state`, and external `phm_*` helpers for rule application, equality checks, display notifications, and SMC programming; uses kernel allocators and `fls()`.
- Risks/study notes: pointer arithmetic walks variable-sized state records via `ps_size`, so size/callback mismatches are dangerous; absence of a Boot-classified entry leaves `boot_ps/current_ps/request_ps` semantics implicit; `power_state_management()` copies `hwmgr->request_ps` into `current_ps` even when `new_ps` was passed separately, which can desynchronize requested vs applied state; error paths free shared buffers aggressively and return generic `-EINVAL`.
