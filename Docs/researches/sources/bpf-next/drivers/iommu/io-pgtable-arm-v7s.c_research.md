# Research: sources/bpf-next/drivers/iommu/io-pgtable-arm-v7s.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgtable-arm-v7s.c`
Purpose: ARMv7 short-descriptor io-pgtable allocator with optional MediaTek PA/TTBR extensions and built-in selftest support.

Important symbols/configuration: `struct arm_v7s_io_pgtable`, layout macros for levels and contiguous mappings, allocation helpers `__arm_v7s_alloc_table()`, mapping/unmapping paths `__arm_v7s_map()`/`__arm_v7s_unmap()`, protection encoding `arm_v7s_prot_to_pte()`, and init entrypoint `io_pgtable_arm_v7s_init_fns`.

Dependencies/integration/risks/study notes: Depends on DMA API for non-coherent table walks, `io_pgtable_cfg` quirks, and architecture-specific memory attribute encoding. The code explicitly rejects partial unmaps of contiguous large mappings, which callers must respect. Important study areas are MediaTek-specific PA bit packing and the table-installation race handling via `cmpxchg_relaxed()`.
