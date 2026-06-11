# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.h`
- Purpose: public interface and core state for AMDGPU user-mode queues, including queue objects, manager state, doorbell metadata, reset/suspend hooks, and ioctl entrypoints.
- Important symbols: `enum amdgpu_userq_state` tracks lifecycle (`UNMAPPED` through `INVALID_VA`); `struct amdgpu_usermode_queue` owns MQD/doorbell/firmware/wptr objects, fence state, hang detection work, debugfs entry, and a VA tracking list; `struct amdgpu_userq_mgr` is the per-file/process queue registry backed by `xarray userq_xa` and per-ring-type `userq_count`.
- Dependency surface: Linux `xarray`, `kref`, `delayed_work`, DRM `drm_file`/`drm_device`, AMDGPU VM/BO/eviction-fence types, and userq fence driver definitions referenced via pointers.
- Integration role: this header ties DRM ioctls, per-process queue accounting, queue object allocation, doorbell assignment, eviction fencing, suspend/resume, reset recovery, and hang/fence IRQ handling into the larger amdgpu process-private state.
- Risks: heavy lifetime coupling between queue, `last_fence`, `fence_drv`, delayed work, and `userq_va_list`; multiple entrypoints imply locking discipline around `userq_mutex` and queue refs is critical; invalid VA and reset flows likely need careful coordination with VM unmap validation helpers.
- Study notes: pair this with `amdgpu_userq_fence.{h,c}` for synchronization semantics and with the unseen queue implementation for how `mqd_create/map/preempt/restore` are dispatched through `struct amdgpu_userq_funcs`.
