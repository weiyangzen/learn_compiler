# Research: sources/bpf-next/drivers/gpu/drm/amd/include/kgd_kfd_interface.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/kgd_kfd_interface.h`
Purpose: private interface between the AMD kernel graphics driver (KGD/AMDGPU side) and KFD. This is a contract header, centered on shared structs/enums and a large callback vtable.

Important symbols/configuration: `enum kfd_preempt_type`, `struct kfd_vm_fault_info`, `struct kfd_local_mem_info`, `struct kgd2kfd_shared_resources`, `struct tile_config`, and especially `struct kfd2kgd_calls`, which exposes queue management, VM programming, debug trap control, TLB invalidation, trap handler programming, HQD reset/dump, and occupancy queries.

Dependencies: directly includes kernel types plus `amdgpu_irq.h` and `amdgpu_gfx.h`; references `struct amdgpu_device`, `mm_struct`, `__user` pointers, and AMDGPU queue constants like `AMDGPU_MAX_QUEUES`.

Integration role: core glue between compute runtime support and graphics driver internals. The callback table is effectively a cross-subsystem ABI inside the kernel tree, and `kgd2kfd_shared_resources` carries hardware partitioning details such as VMID and doorbell ownership.

Risks/study notes: very high ABI fragility. Function-pointer ordering and struct layout must stay synchronized with implementations. Several callbacks are version- or family-sensitive (`get_cu_occupancy`, scratch backing comments, debug trap controls), so nullability and conditional support are important even though not encoded in types.
