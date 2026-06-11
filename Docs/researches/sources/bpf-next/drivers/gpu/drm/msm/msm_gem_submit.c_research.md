# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gem_submit.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_submit.c`
- Purpose: implements the legacy GEM submit ioctl path, from userspace command/BO parsing through scheduler job creation, locking, pinning, relocation patching, fence export, and enqueue.
- Important symbols: `submit_create()` allocates `struct msm_gem_submit`, a hardware fence, and the `drm_sched_job`; `submit_lookup_objects()` and `submit_lookup_cmds()` validate user arrays; `submit_lock_objects()` / `_vmbind()` use `drm_exec`; `submit_pin_objects()` resolves/pins VMAs and moves BOs into pinned LRU state.
- Synchronization model: queue-wide `queue->lock` serializes submit setup and fence-id allocation; object/VM locking uses `drm_exec`; implicit synchronization comes from `drm_sched_job_add_implicit_dependencies()` unless disabled by flags.
- Relocation path: `submit_reloc()` maps the command buffer CPU-side, validates monotonic reloc offsets, resolves target BO IOVAs, applies shift/or transforms, and patches dwords in-place. This is rejected if `gpu->allow_relocs` is false.
- Fence handling: input fences may arrive via sync_file or syncobj dependencies; output fence can be exported as fence FD and/or stored in `queue->fence_idr`; `submit_attach_object_fences()` updates BO or VM reservation objects with the scheduled completion fence.
- Integration role: this is the main bridge between userspace UAPI (`drm_msm_gem_submit`) and ringbuffer scheduling via `drm_sched_entity_push_job()`.
- Risks/study notes: heavy error-path complexity; BOs are pinned before command validation completes; vmbind and non-vmbind contexts diverge in validation/reloc handling; user-provided fence sequence numbers rely on queue-lock serialization plus `idr` assumptions.
