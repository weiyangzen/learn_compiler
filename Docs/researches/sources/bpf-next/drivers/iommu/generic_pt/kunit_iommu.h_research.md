# Research: sources/bpf-next/drivers/iommu/generic_pt/kunit_iommu.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/kunit_iommu.h`
Purpose: shared KUnit fixture/bootstrap for generic-PT IOMMU tests. Important symbols are `struct kunit_iommu_priv`, synthetic domain ops (`kunit_pt_ops`), dummy `change_top/get_top_lock` driver hooks, and `pt_kunit_priv_init()` which builds a per-format test instance and derives safe page-size/VA ranges. Integration role: centralizes test-domain construction so both generic-format tests and IOMMU behavior tests run against the same per-format harness. Risks/study notes: 32-bit builds deliberately reduce coverage, and feature defaults are massaged so KUnit can exercise more of the compiled feature matrix.
