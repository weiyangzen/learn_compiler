# Research: sources/bpf-next/drivers/iommu/generic_pt/iommu_pt.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/iommu_pt.h`
Purpose: the main generic IOMMU page-table engine: map/unmap, iova-to-phys, dirty tracking, top-level growth, flush coordination, info export, init/deinit, and symbol export. Important symbols include the `DOMAIN_NS(...)`/`NS(...)` mangling, `make_range*()`, `compute_best_pgsize()`, `increase_top()`, `NS(map_range)`, `NS(unmap_range)`, `NS(read_and_clear_dirty)`, `pt_iommu_init()`, and the per-format ops table. Dependencies are the format-provided `pt_*` hooks, generic IOMMU APIs, `iommu-pages` helpers for coherent/incoherent table memory, and `pt_iter.h`; integration-wise every concrete backend reuses this header as the implementation. Risks/study notes: concurrency is subtle (`cmpxchg`, SW-bit release/acquire, dynamic-top races), flush behavior depends on feature flags, and many fast/slow paths intentionally trade text size for specialization.
