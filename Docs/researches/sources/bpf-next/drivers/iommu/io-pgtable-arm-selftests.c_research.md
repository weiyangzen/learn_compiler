# Research: sources/bpf-next/drivers/iommu/io-pgtable-arm-selftests.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgtable-arm-selftests.c`
Purpose: KUnit tests for generic ARM LPAE io-pgtable implementations.

Important symbols/configuration: Dummy TLB ops, `arm_lpae_run_tests()`, and `arm_lpae_do_selftests()` covering `ARM_64_LPAE_S1` and `ARM_64_LPAE_S2` across multiple page-size and IAS/OAS combinations.

Dependencies/integration/risks/study notes: Uses public `alloc_io_pgtable_ops()` APIs and validates map/unmap/iova translation behavior, overlap rejection, and high-address corner cases. Test coverage is functional rather than concurrency/spec invalidation focused. Useful as an executable summary of expected page-table library semantics.
