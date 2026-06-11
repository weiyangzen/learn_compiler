# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt.c`
Purpose: primary GT lifecycle/orchestration unit covering allocation, early/full init, MMIO setup, engine/LRC priming, suspend/resume/runtime PM, reset, restart, and wedge declaration. Important symbols/config: `xe_gt_init_early()`, `xe_gt_init()`, `gt_init_with_gt_forcewake()`, `gt_init_with_all_forcewake()`, `gt_reset_worker()`, `do_gt_reset()`, `do_gt_restart()`, `xe_gt_record_default_lrcs()`, `emit_wa_job()`, `xe_gt_sanitize_freq()`, and GSC-specific reset prep via `xe_gsc_wa_14015076503()`. Dependencies/integration: central hub for GuC/uC bringup, MCR, PAT/MOCS, GGTT, migrate, SR-IOV PF/VF hooks, engine IRQs, sysfs/debugfs-facing helpers, and GT ordered workqueue reset sequencing. Risks/study: many forcewake/runtime-PM pairings and platform branches, reset failures wedge the device, WA jobs synthesize direct MI/ALU register programming, and GSC/GuC/SR-IOV restart interactions make reset paths the highest-complexity area.
