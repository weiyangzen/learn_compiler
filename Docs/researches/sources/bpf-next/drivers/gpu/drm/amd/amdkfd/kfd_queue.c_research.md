# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_queue.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_queue.c`
- Purpose: low-level queue object and buffer management, plus computed sizing for context-save/restore, debug memory, and EOP buffers.
- Important symbols/configuration: `init_queue`, `uninit_queue`, `kfd_queue_buffer_get`, `kfd_queue_acquire_buffers`, `kfd_queue_release_buffers`, `kfd_queue_unref_bo_vas`, `kfd_queue_ctx_save_restore_size`, and the gfx-version-dependent sizing helpers/macros for SGPR/VGPR/HWREG/LDS/context-save layout.
- Dependencies: topology properties, AMDGPU VM/BO lookup and reservation APIs, optional SVM path for CWSR backing, and queue/process-device structs from `kfd_priv.h`.
- Integration role: validates that userspace-provided queue pointers and backing BOs match exact GPU mappings, then computes the per-device resource sizes that queue creation and CRIU rely on.
- Risks: strict page-aligned size matching can reject partially valid mappings; GFX7/GFX8 AQL queues use a special “appears twice actual size” rule; CWSR fallback to SVM is only for the context-save area; sizing logic contains many hardcoded gfx-version constants and formulas.
- Study notes: `kfd_queue_ctx_save_restore_size` is the sizing source of truth for `ctl_stack_size`, `debug_memory_size`, `cwsr_size`, and `eop_buffer_size`, so it is worth reading before the queue-creation and restore paths.
