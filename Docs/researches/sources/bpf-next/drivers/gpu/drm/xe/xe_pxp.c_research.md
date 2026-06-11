# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pxp.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp.c`
- Purpose: core PXP lifecycle/state machine for protected content. It gates support, checks readiness, starts/terminates the default HWDRM session, tracks protected queues/BO keys, and handles suspend/resume plus PXP IRQs.
- Important symbols: `xe_pxp_init()`, `xe_pxp_get_readiness_status()`, `pxp_start()`, `pxp_terminate()`, `pxp_irq_work()`, `xe_pxp_exec_queue_add/remove()`, `xe_pxp_key_assign()`, `xe_pxp_bo_key_check()`. State transitions are driven by `enum xe_pxp_status` and `activation`/`termination` completions.
- Dependencies/integration: depends on forcewake/MMIO (`KCR_*` regs), HuC/GSC readiness, runtime PM, execution queues, and `xe_pxp_submit_*()` for VCS/GSCCS-side commands. `xe_query.c` exposes readiness to userspace.
- Risks: concurrency is the main complexity. Start/terminate paths coordinate mutex, spinlock, completions, IRQ workqueue, and PM refs. BO key validity is explicitly race-prone by design; callers must tolerate invalidation at any time. Platform/FW gating is strict, including Panther Lake GSC build check.
- Study notes: read alongside `xe_pxp_types.h` for states/data layout and `xe_pxp_submit.c` for the actual firmware/hardware submissions.
