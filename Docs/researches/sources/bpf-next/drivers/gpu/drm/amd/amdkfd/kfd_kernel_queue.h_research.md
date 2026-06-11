# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.h

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.h`
- Purpose: declares the kernel queue API and the `struct kernel_queue` layout.
- Important symbols: `kq_acquire_packet_buffer`, `kq_submit_packet`, `kq_rollback_packet`, fields for queue memory objects, pending write pointers, and fence storage.
- Dependencies: depends on `kfd_priv.h` types, `mqd_manager`, `queue`, and `kfd_mem_obj`.
- Integration role: shared contract for internal queue users and the implementation in `kfd_kernel_queue.c`.
- Risks: ownership/lifetime is manual; the union of `wptr64_kernel` and `wptr_kernel` means callers must respect `doorbell_size`.
- Study notes: comments document the acquire/submit/rollback protocol; `fence_mem_obj`/`fence_*` fields exist here but are not exercised in the visible implementation.
