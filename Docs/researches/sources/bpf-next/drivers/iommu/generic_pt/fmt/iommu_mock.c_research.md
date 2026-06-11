# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_mock.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_mock.c`
Purpose: special AMDv1-derived instantiation used for IOMMUFD/selftest scenarios, notably with altered page-size geometry. Important symbols are `AMDV1_IOMMUFD_SELFTEST`, `PT_FMT_VARIANT mock`, and `PT_SUPPORTED_FEATURES 0`. Integration role: provides a stripped-down test-only backend without production feature bits. Study note: this is not a distinct hardware format; it is a test harness variant of AMDv1.
