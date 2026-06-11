# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.c

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.c`
- Purpose: implements user-queue-backed `dma_fence` objects plus two ioctls: one to signal queue progress into BO/syncobj reservations, and one to export wait dependencies as userq fence info.
- Important symbols: `amdgpu_userq_fence_driver_alloc/free/process/destroy` manage a seq64-backed timeline; `amdgpu_userq_fence_create` builds a fence for the queue’s current WPTR; `amdgpu_userq_signal_ioctl` associates that fence with GEM reservations and syncobjs; `amdgpu_userq_wait_count_fences` and `amdgpu_userq_wait_return_fence_info` collect dependency fences and convert AMDGPU userq fences into `(va, seqno)` records.
- Dependency surface: Linux `kref`, `dma_fence`, `xarray`, DRM `drm_exec`, `drm_syncobj`, GEM lookup helpers, reservation-object fence iteration, and AMDGPU VM/BO mapping helpers for reading the queue write pointer.
- Integration role: bridges user-mode queue progress tracking with standard DRM synchronization primitives so external BOs and syncobjs can depend on queue completion, and userspace can wait on mixed dependencies while extracting only userq-relevant fences.
- Risks: nontrivial refcounting and delayed release path (`call_rcu`) around `fence_drv`, `fence_drv_array`, `queue->last_fence`, and `fence_drv_xa`; `amdgpu_userq_signal_ioctl` manually unlocks `userq_mutex` only on the success path after fence creation, so callers must rely on `amdgpu_userq_get` semantics carefully; fallback waiting in `amdgpu_userq_wait_add_fence` blocks in-kernel if userspace underallocates `num_fences`.
- Study notes: key design detail is that old fence drivers are stashed in `waitq->fence_drv_xa` so fences created before queue/fence-driver rollover remain queryable; this is the main lifetime-preservation mechanism to verify in the rest of the subsystem.
