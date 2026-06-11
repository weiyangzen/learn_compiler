# Research: sources/bpf-next/drivers/iommu/io-pgtable-arm.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgtable-arm.c`
Purpose: Generic ARM LPAE io-pgtable library for stage-1, stage-2, and Mali formats, including mapping, unmapping, dirty tracking, and page-table walking.

Important symbols/configuration: `struct arm_lpae_io_pgtable`, address/level macros, alloc/free helpers `__arm_lpae_alloc_pages()`/`__arm_lpae_free_pages()`, core map/unmap walkers `__arm_lpae_map()`/`__arm_lpae_unmap()`, format-specific allocators `arm_64_lpae_alloc_pgtable_s1/s2`, `arm_32_*`, `arm_mali_lpae_alloc_pgtable()`, and exported init tables.

Dependencies/integration/risks/study notes: Central dependency for multiple IOMMU drivers via `alloc_io_pgtable_ops()`. Correctness hinges on stage-specific attribute encoding, concatenated-PGD rules, custom allocator support, and careful synchronization for non-coherent walkers using the software sync bit. Risks include subtle block-vs-table overwrite cases, dirty-bit semantics limited to `ARM_64_LPAE_S1`, and strict IOVA/OAS/quirk validation paths.
