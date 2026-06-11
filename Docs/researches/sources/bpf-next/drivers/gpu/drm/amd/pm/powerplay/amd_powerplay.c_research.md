# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/amd_powerplay.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/amd_powerplay.c`
- Purpose: top-level AMDGPU PowerPlay adapter exposing `amd_pm_funcs` and the IP block lifecycle around `pp_hwmgr`.
- Important symbols/configuration: `amd_powerplay_create/destroy`, `pp_ip_funcs`, `pp_smu_ip_block`, and the large `pp_dpm_funcs` vtable. Thermal shutdown handling lives in `pp_swctf_delayed_work_handler()`. Runtime control flows through wrappers like `pp_dpm_force_performance_level()`, fan/sensor methods, BACO hooks, power profile switching, and clock queries.
- Dependencies: consumes `pp_hwmgr`, `hwmgr_*` lifecycle helpers, `phm_*` helper layer, `amdgpu_bo_*`, firmware release helpers, and many callback tables under `hwmgr->hwmgr_func`/`smumgr_funcs`.
- Integration role: this file is the compatibility/service layer between core AMDGPU PM interfaces and backend ASIC-specific managers. It owns the IP block registration and forwards almost every policy operation into `hwmgr`.
- Risks: many APIs degrade to `0` or `-EOPNOTSUPP` when callbacks are absent, so behavior varies widely by ASIC/backend. `pp_dpm_set_pp_table()` copies `size` bytes into a duplicated table without visible bounds checking against `soft_pp_table_size`; correctness depends on caller discipline. Several paths require `AMD_DPM_FORCED_LEVEL_MANUAL`, so user-visible controls are mode-sensitive.
- Study notes: use this as the call-routing map. The `pp_dpm_funcs` table shows the externally reachable surface area, while `pp_ip_funcs` shows init/suspend/resume sequencing.
