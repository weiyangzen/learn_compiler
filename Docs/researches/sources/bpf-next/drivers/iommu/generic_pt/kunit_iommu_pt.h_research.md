# Research: sources/bpf-next/drivers/iommu/generic_pt/kunit_iommu_pt.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/kunit_iommu_pt.h`
Purpose: KUnit suite for end-to-end IOMMU-domain behavior on top of the generic PT engine. Important tests cover dynamic-top growth, mixed page-size mapping, converting tables back into large leaves, unmap semantics on large-page splits, randomized overlap/unmap churn, boundary regressions, and leak checking via `NR_SECONDARY_PAGETABLE`. Dependencies are the shared fixture in `kunit_iommu.h`, `pt_iter.h`, and Linux `iommu_map/unmap/iova_to_phys`; integration role is validating the generic mapper/unmapper rather than only format encodings. Study note: the random-map test plus maple-tree shadow state is the most representative stress test for map/unmap corner cases.
