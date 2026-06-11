# Research: sources/bpf-next/include/uapi/drm/panthor_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/panthor_drm.h`
- Purpose: Panthor DRM ABI for newer Mali CSF hardware, with strong extensibility rules, device queries, VM creation/binding, BO lifecycle, scheduling groups/queues, tiler heaps, BO sync/labels, and userspace MMIO mapping for flush IDs.
- Important symbols/configuration: the file starts with ABI design rules and introduces `drm_panthor_obj_array` plus `DRM_PANTHOR_OBJ_ARRAY()` for versioned indirect arrays; synchronization is unified through `drm_panthor_sync_op`; device discovery is `drm_panthor_dev_query` with typed payloads for GPU, CSIF, timestamp, and group-priority info.
- Important symbols/configuration: VM flow is `VM_CREATE`, `VM_BIND`, `VM_GET_STATE`, with per-op flags for read-only/noexec/uncached map and optional async queueing; execution flow is group-centric: create queues, create a group bound to a VM and core masks, submit per-queue command streams through `drm_panthor_group_submit`.
- Important symbols/configuration: BOs support `NO_MMAP` and `WB_MMAP`, optional `exclusive_vm_id`, explicit mmap-offset querying, explicit BO sync for cache maintenance, and imported-BO detection via `BO_QUERY_INFO`; tiler heaps are first-class objects with chunk sizing and in-flight throttling.
- Dependencies: includes `drm.h`; uses enum-based ioctl generation macro `DRM_IOCTL_PANTHOR()`, object-array versioning, syncobj/timeline-syncobj conventions, and fixed-width pointers everywhere.
- Integration role: this is a modern explicit GPU API: userspace queries hardware limits, creates a VM, binds BOs into that VM, creates scheduling groups and queues with explicit priorities/core masks, submits GPU command streams, and tracks failures via VM/group state ioctls.
- Risks: padding and MBZ enforcement is pervasive; async VM_BIND can render a VM permanently unusable (`DRM_PANTHOR_VM_STATE_UNUSABLE`); queue/group/core-mask parameters are constrained by queried hardware masks and allowed priorities; imported BOs are explicitly non-coherent and require `BO_SYNC`.
- Study notes: the file is unusually self-describing. Read it top-down: ABI rules, object-array/versioning, device queries, VM model, BO model, scheduling groups, then tiler heaps and MMIO details. Compared with `panfrost_drm.h`, this is the CSF-era explicit scheduling/VM interface rather than a simple job-manager submission ABI.
