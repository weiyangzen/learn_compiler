# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_iommu.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_iommu.c`
- Purpose: MSM IOMMU/MMU backend, including generic domain attachment, per-process page-table creation for GPU VM_BIND/private VMs, PRR sparse mappings, TLB flush hooks, and GPU/display fault plumbing.
- Core types: `struct msm_iommu` wraps a top-level `iommu_domain`; `struct msm_iommu_pagetable` wraps an `io_pgtable_ops` TTBR0 pagetable with custom alloc/free support and prealloc accounting.
- Mapping logic: `calc_pgsize()` chooses the largest compatible page size; `msm_iommu_pagetable_map()` iterates S/G entries and maps them through io-pgtable ops; `msm_iommu_pagetable_map_prr()` maps a shared zero page for `MAP_NULL` sparse regions; unmap loops continue after partial failures to reduce dangling mappings.
- VM_BIND support: unmanaged pagetables install custom `alloc`/`free`, force PAGE_SIZE granularity, and use a kmem_cache-backed prealloc pool (`prealloc_count`, `prealloc_allocate`, `prealloc_cleanup`) so async pgtable updates do not allocate in the execution path.
- Initialization details: `msm_iommu_pagetable_create()` clones TTBR1 config from the arm-smmu/qcom hook, converts it to TTBR0, installs custom TLB ops, and on the first pagetable enables TTBR0 plus PRR support in the adreno SMMU private hook.
- Fault path: GPU faults optionally retrieve richer `adreno_smmu_fault_info` and forward to the driver’s registered handler; display faults use a simpler handler.
- Integration role: MMU backend for both render VMs and display scanout VMs; tightly coupled to qcom arm-smmu private callbacks and VM_BIND logic.
- Risks/study notes: several behaviors rely on arm-smmu/qcom private hooks existing; unmanaged VMs deliberately restrict page size to 4K to make remap/unmap semantics safe; ASID handling is intentionally simplified.
