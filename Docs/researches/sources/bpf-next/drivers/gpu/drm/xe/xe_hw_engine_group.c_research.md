# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group.c`
- Purpose: groups engines that share fault-sensitive resources and arbitrates between long-running fault mode (`EXEC_MODE_LR`) and DMA-fence mode across attached exec queues.
- Important symbols/configuration: `xe_hw_engine_setup_groups()` creates three groups (RCS/CCS, BCS, VCS/VECS); `xe_hw_engine_group_add_exec_queue()` may suspend LR queues when joining a DMA-fence group; `xe_hw_engine_group_get_mode()` upgrades/downgrades `mode_sem` and switches modes; `xe_hw_engine_group_suspend_faulting_lr_jobs()` and `xe_hw_engine_group_wait_for_dma_fence_jobs()` implement the transition work.
- Dependencies/integration: depends on exec-queue suspend/resume ops, VM execution mode helpers, sync entries, GT stats, and per-group async `resume_wq`.
- Risks: mode transitions combine locking, queue suspension, fence waits, and async resume; `-EAGAIN` path retries after waiting on provided syncs; only fault-mode VMs participate, so mixed workloads require careful reasoning.
