# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device.c`
- Purpose: top-level KFD device lifecycle for AMD GPUs. It probes supported ASIC/IP versions, fills `kfd_dev::device_info`, allocates shared kernel memory/doorbells, creates per-partition `kfd_node`s, and bridges suspend/resume/reset/interrupt paths between amdgpu and KFD.
- Important symbols: `kgd2kfd_probe`, `kgd2kfd_device_init`, `kgd2kfd_device_exit`, `kgd2kfd_suspend/resume`, `kgd2kfd_pre_reset/post_reset`, `kgd2kfd_interrupt`, `kgd2kfd_vmfault_fast_path`; helpers `kfd_device_info_init`, `kfd_cwsr_init`, `kfd_gws_init`, `kfd_setup_interrupt_bitmap`; the GTT suballocator API `kfd_gtt_sa_*`; global lock state `kfd_locked`.
- Dependencies/configuration: tightly coupled to `amdgpu` firmware/IP version queries, `kfd2kgd_calls`, XCP/partitioning (`amdgpu_xcp_*`), topology, SVM, SMI, doorbells, queue manager startup, and per-generation CWSR trap blobs. Most policy is hard-coded through large `IP_VERSION(...)` switch tables.
- Integration role: this is the entry point that turns an `amdgpu_device` into KFD-visible compute nodes with VMID ranges, interrupt routing, queue managers, GWS allocation, and reset/process-eviction behavior.
- Risks: many generation-specific switches silently fall back to defaults; unsupported IPs just log and disable KFD. `kgd2kfd_device_init` uses `partition_mode` later in the node loop even though it is only assigned in the XCP branch visible here, so correctness depends on external invariants. Interrupt handling races with teardown are mitigated only by a `NULL` check on `kfd->nodes[i]`.
- Study notes: read this together with `kfd_device_queue_manager.c`, `kfd_doorbell.c`, and event/reset handlers. The key mental model is “one `kfd_dev` per GPU, multiple `kfd_node`s per partition/XCP”.
