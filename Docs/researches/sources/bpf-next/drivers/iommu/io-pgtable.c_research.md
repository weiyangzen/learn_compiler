# Research: sources/bpf-next/drivers/iommu/io-pgtable.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgtable.c`
Purpose: Generic dispatcher that selects the io-pgtable backend by format and wires allocation/free through backend init tables.

Important symbols/configuration: `io_pgtable_init_table[]`, `check_custom_allocator()`, `alloc_io_pgtable_ops()`, and `free_io_pgtable_ops()`.

Dependencies/integration/risks/study notes: Build-time feature gates decide which formats exist; runtime validation rejects unsupported custom allocator usage unless the backend advertises `IO_PGTABLE_CAP_CUSTOM_ALLOCATOR`. This is the cross-architecture integration seam, so backend registration correctness matters more than algorithmic complexity here.
