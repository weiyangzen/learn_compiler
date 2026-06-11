# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_execlist.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_execlist.c`
Purpose: legacy/non-GuC submission backend implementing execlist port scheduling, interrupt/timer-driven dispatch, per-queue DRM scheduler integration, and backend ops for exec queues when GuC is disabled. Important symbols: `xe_execlist_port_create/destroy()`, `__start_lrc()`, port active-list management, `execlist_run_job()`, `execlist_exec_queue_init()`, and `execlist_exec_queue_ops`. Dependencies/integration: uses MMIO ring registers, LRC descriptors, HWSP setup, per-engine IRQ handlers, DRM scheduler, and `xe_device_uc_enabled()` to gate backend selection. Risks/study notes: many backend ops are marked `/* NIY */`, so feature parity is incomplete here; a fallback timer (`irq_fail`) compensates for interrupt handling races; active-queue arbitration is priority-list based and only uses `lrc[0]`, consistent with non-parallel execlist expectations.
