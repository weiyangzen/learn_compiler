# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_process.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_process.c`
- Purpose: lifecycle manager for `struct kfd_process`: creation, MMU-notifier registration, sysfs/procfs exposure, per-device VM binding, CWSR/IB setup, queue eviction/restore, XNACK mode selection, interrupt draining, and exception delivery.
- Important symbols/configuration: `kfd_create_process`, `create_process`, `kfd_process_notifier_release_internal`, `kfd_process_device_init_vm`, `kfd_process_evict_queues`, `kfd_process_restore_queues`, `kfd_process_xnack_mode`, `kfd_reserved_mem_mmap`, `kfd_process_drain_interrupts`, plus sysfs/procfs helpers and restore/evict workers.
- Dependencies: MMU notifier/SRCU/workqueues, AMDGPU GPUVM alloc/map/sync helpers, PQM/DQM operations, SVM, debug trap support, reset workqueues, runtime PM, and sysfs/kobject APIs.
- Integration role: owns the per-mm KFD object that ties process address space, per-device state, queue management, eviction fences, and debugger/runtime state together.
- Risks: teardown is concurrency-heavy and ordered around MMU notifier callbacks, SRCU lookups, workqueues, and GPU reset; `kfd_process_free_id` looks inconsistent with `kfd_process_alloc_id` because it only frees when `context_id == KFD_CONTEXT_ID_PRIMARY`; `kfd_procfs_show` returns `0` for `"pasid"` in the visible code, which is worth verifying.
- Study notes: the most relevant flows here are `create_process` -> `kfd_process_device_init_vm` -> queue creation, and MMU notifier release -> dequeue -> PQM teardown -> deferred object free.
