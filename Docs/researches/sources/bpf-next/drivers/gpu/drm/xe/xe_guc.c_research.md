# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc.c

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc.c`
- Main GuC lifecycle/orchestration unit: parameter block assembly, firmware upload/reset, MMIO/CT communication setup, post-hwconfig bring-up, suspend/resume, IRQ dispatch, and optional G2G plumbing.
- Important configuration builders are `guc_ctl_*()` helpers, `guc_init_params[_post_hwconfig]()`, `__xe_guc_upload()`, `xe_guc_min_load_for_hwconfig()`, `xe_guc_init_post_hwconfig()`, and `xe_guc_post_load_init()`. Platform/workaround gates are everywhere (`XE_GT_WA`, `GRAPHICS_VER*`, SR-IOV PF/VF, media GT handling).
- Integration role is top-level coordination across `xe_uc_fw`, ADS, CT, submit, capture, log, power control, and VF/PF migration. Main risks are phased initialization ordering, version-sensitive feature opt-ins, MMIO protocol retry/timeout complexity, and the dormant-but-implemented G2G path (`xe_guc_g2g_wanted()` currently always false).
