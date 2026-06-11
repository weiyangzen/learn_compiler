# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/mm.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/mm.c`
- Purpose: manages hyp stage-1 mappings, private VA allocation, vmemmap backing, fixmap/fixblock machinery, vector mapping, stack mapping, and memcache refill.
- Important symbols/config: global `pkvm_pgtable`, `pkvm_pgd_lock`, `hyp_memory[]`, `hyp_memblock_nr`, `__hyp_vmemmap`, `__io_map_base`; mapping helpers `pkvm_create_mappings*()`, `__pkvm_create_private_mapping()`; fixmap APIs `hyp_fixmap_map()/unmap()` and `hyp_fixblock_map()/unmap()`; `hyp_create_idmap()` splits VA space for idmap/IO/vmemmap.
- Dependencies/integration: used by setup, mem protection, FF-A proxy pinning, stacktrace overflow stack access, and tracing backing admission. Uses `kvm_pgtable_hyp_map`, page allocator, and host donation helpers.
- Risks/study notes: fixmap correctness depends on explicit break-before-make style invalidation; private VA allocation is monotonic; `create_fixblock()` is only present for smaller page sizes and affects performance of guest page cache maintenance.
