# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.c`
- Purpose: PASID allocation/freeing and VMID management for GPU virtual memory contexts.
- Important symbols/configuration: cyclic xarray PASID allocator (`amdgpu_pasid_alloc/free`), delayed PASID free via fence callback, VMID compatibility helpers, idle/reserved/reused VMID grab paths, reserved VMID management, reset helpers, and VMID manager init/fini.
- Dependencies: xarray, dma-fence/dma-resv, `amdgpu_sync`, VM/job/ring structures, fence contexts, and VM manager topology (`first_kfd_vmid`, `concurrent_flush`).
- Integration role: provides the per-process/per-VM addressing identifiers that tie user VMs to VM page tables and hub-local VMID slots during submission.
- Risks: correctness depends on subtle fence-context comparisons and LRU ordering; fairness is partly enforced by `ring->vmid_wait`; reserved VMID support is singleton per VM hub manager; GC/MMHUB generation differences alter how many VMIDs are managed.
- Study notes: the VMID grab path is the main logic to study. It first looks for an idle slot, then prefers reserved or reusable VMIDs, and finally decides whether a TLB flush or GDS switch is needed.
