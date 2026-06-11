# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_migrate.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_migrate.c`
- Purpose: implements the Xe migration backend: a dedicated migration VM, migration exec queue, and batch-buffer emitters for BO copy, clear, VRAM<->SRAM transfer, CCS metadata handling, GPU page-table updates, and limited GPU-assisted CPU memory access.
- Important symbols/configuration: `struct xe_migrate` holds the queue, self-referential PT BO, batch base offsets, suballoc manager, last fence, and dGPU chunk sizing; key constants include `NUM_PT_SLOTS`, `NUM_KERNEL_PDE`, `IDENTITY_OFFSET`, `MAX_PREEMPTDISABLE_TRANSFER`, `MAX_CCS_LIMITED_TRANSFER`, and `MAX_PTE_PER_SDI`; major paths are `xe_migrate_init()`, `__xe_migrate_copy()`, `xe_migrate_clear()`, `xe_migrate_update_pgtables()`, `xe_migrate_vram()`, and `xe_migrate_access_memory()`.
- Dependencies/integration/risks: tightly coupled to `xe_vm`, PT encode ops, `xe_bb`, `xe_sched_job`, `xe_exec_queue`, `xe_bo`, `drm_suballoc_manager`, fences, and platform capability checks (`flat_ccs`, USM, dGPU/iGPU, graphics version); correctness depends on chunk sizing, identity-map decisions, CCS aux-state copying, TLB invalidation ordering, and `job_mutex` serialization around the migrate queue.
