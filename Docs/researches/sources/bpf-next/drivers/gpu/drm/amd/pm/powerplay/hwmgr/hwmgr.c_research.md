# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr.c`
- Purpose: main hardware-manager lifecycle and ASIC dispatch logic.
- Important symbols/configuration: `hwmgr_early_init()` selects `smumgr_funcs`, initializes backend function pointers, adjusts feature masks/capabilities per family/chip, and handles quirks like disabling MCLK DPM on specific Bonaire variants. `hwmgr_hw_init/hw_fini/suspend/resume` orchestrate PPT init, backend init, power-state table setup, ASIC bring-up, DPM enablement, and thermal control. `hwmgr_handle_task()` routes high-level tasks like display changes and user state requests.
- Dependencies: external SMU function tables (`ci_smu_funcs`, `vega10_smu_funcs`, etc.), backend init helpers (`smu7_init_function_pointers`, `vega10_hwmgr_init`, `smu10_init_function_pointers`), `psm_*` power-state helpers, and `phm_*` wrapper APIs.
- Integration role: this is the core ASIC selection and lifecycle coordinator underneath `amd_powerplay.c`.
- Risks: capability/feature behavior is heavily table-free and encoded in `switch` statements, so adding ASICs or auditing support requires careful control-flow tracing. Several features are explicitly masked off for families/chips; user-visible PM behavior depends on these early decisions.
- Study notes: this is the best file to understand supported generations and why each one gets different SMU/hwmgr plumbing. The `workload_prority` field is misspelled throughout, so search accordingly.
