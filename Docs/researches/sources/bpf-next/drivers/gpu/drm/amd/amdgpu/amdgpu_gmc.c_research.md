# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c`
- Purpose: shared GPU memory-controller logic: VRAM/GART/AGP placement, PDE/PTE helpers, PDB0 setup, VM fault filtering and retry handling, TLB flush paths, RAS init aggregation, TMZ/noretry policy, NPS memory partition sysfs/request flow, and VRAM info queries.
- Important symbols/configuration: `amdgpu_gmc_pdb0_alloc/init_pdb0`, `amdgpu_gmc_vram_location/sysvm_location/gart_location/agp_location`, retry-fault filter ring/hash (`amdgpu_gmc_filter_faults*`), VM invalidation engine allocation bitmap `AMDGPU_VMHUB_INV_ENG_BITMAP`, KIQ-based PASID flush (`amdgpu_gmc_flush_gpu_tlb_pasid`), TMZ and noretry policy setters, and memory-partition sysfs handlers (`current_memory_partition`, `available_memory_partition`).
- Dependencies: TTM/BO APIs, IRQ/IH timestamping, VM fault handling, reset-domain locking, KIQ ring PM4 callbacks, XGMI hive state, PSP memory-partition requests, atom firmware VRAM info, and discovery/ACPI NUMA helpers.
- Integration role: this is the shared GMC policy layer between generic VM/memory-management code and ASIC-specific `gmc_funcs`/`vmhub` implementations. It also exposes operator-visible partition controls through sysfs.
- Risks: many branches depend on exact IP versions and virtualization/XGMI topology; fault filtering relies on timestamp ordering and reuse of a compact ring/hash structure, so correctness is subtle; NPS mode writes only stage a request and require driver reload; TLB flush path selection depends on multiple readiness flags and reset semaphores.
- Study notes: the file breaks cleanly into three themes: address-space layout, VM fault/TLB control, and memory partitioning. The NPS/XGMI logic is the least self-contained because it bridges discovery, firmware, and hive coordination.
