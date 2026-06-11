# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_uc.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_uc.c`
- Purpose: orchestrates GuC/HuC/GSC/WOPCM lifecycle across init, post-hwconfig setup, load, reset, start/stop, suspend/resume, and wedge handling.
- Important symbols: staged init (`xe_uc_init_noalloc`, `xe_uc_init`, `xe_uc_init_post_hwconfig`), hardware load path (`xe_uc_load_hw`, with SR-IOV VF special case `vf_uc_load_hw`), reset/sanitize helpers, and runtime/system suspend/resume hooks.
- Dependencies/integration: delegates almost all concrete work to subsystem modules (`xe_guc_*`, `xe_huc_*`, `xe_gsc_*`, `xe_wopcm_init`, `xe_gt_record_default_lrcs`). It is the coordination layer that checks `xe_device_uc_enabled()` and `IS_SRIOV_VF()`.
- Risks/study notes: ordering matters: on PF/non-VF paths HuC upload precedes GuC upload, GuC communication must be enabled before post-load steps, and HuC auth failure is downgraded to non-fatal. `uc_reset_wait()` loops until reset-prepare succeeds, so reset convergence assumptions matter.
