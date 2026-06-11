# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_exec_queue.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_exec_queue.c`
Purpose: core exec-queue object implementation covering allocation/init/fini, LRC creation, bind-queue creation, multi-queue groups, user extension/property parsing, queue create/destroy/get/set ioctls, run-tick updates, fence tracking, and GGTT-context rebase helpers. Important symbols: `xe_exec_queue_create*()`, `xe_exec_queue_destroy()`, `xe_exec_queue_create_ioctl()`, `xe_exec_queue_destroy_ioctl()`, `exec_queue_set_property_funcs[]`, multi-queue helpers, last-fence/TLB-inval fence getters/setters, `xe_exec_queue_update_run_ticks()`, `xe_exec_queue_contexts_hwsp_rebase()`. Dependencies/integration: deep coupling with VM, LRC, scheduler backends, HW engine groups, migration VM, PXP, SR-IOV fixups, DRM syncobj, xarray-based per-file IDs, and backend `ops`. Risks/study notes: multi-queue groups retain secondary LRC refs in the primary group and cannot remove queues individually; queue creation must delay publishing until after backend init; `xe_exec_queue_kill()` walks `multi_gt_list` and assumes VM compute-queue membership; many property checks depend on whether the queue is being created (`!q->xef`) versus already published.
