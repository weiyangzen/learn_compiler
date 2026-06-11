# Research: sources/bpf-next/arch/sparc/include/asm/iommu-common.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/iommu-common.h`
- Purpose: shared SPARC IOMMU map-table allocator metadata and public allocator/free APIs.
- Key symbols/config: pool sizing constants, `struct iommu_pool`, `struct iommu_map_table`, flags `IOMMU_HAS_LARGE_POOL`, `IOMMU_NO_SPAN_BOUND`, `IOMMU_NEED_FLUSH`, and exported helpers `iommu_tbl_pool_init`, `iommu_tbl_range_alloc`, `iommu_tbl_range_free`.
- Dependencies/integration: consumed by sparc64 IOMMU/ATU implementations and DMA-mapping code.
- Risks/study notes: allocator behavior depends on `table_shift`, pool partitioning, and lazy-flush policy; span-boundary rules are explicit state, so callers must match hardware constraints.
