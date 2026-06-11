# Research: sources/bpf-next/arch/sparc/kernel/of_device_common.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/of_device_common.c`
Purpose: shared OF platform-device helpers used by both 32-bit and 64-bit implementations. Important symbols are `irq_of_parse_and_map()`, `of_address_to_resource()`, `of_iomap()`, `of_propagate_archdata()`, and bus-translation helpers `of_out_of_range()`, `of_bus_default_map()`, `of_bus_sbus_match()`. Dependencies are `platform_device` archdata layout, generic OF APIs, and arch-specific `of_ioremap()` supplied elsewhere. Integration role: common glue for resource lookup, DMA/IOMMU archdata propagation, and bus-agnostic address translation primitives. Risk/study note: `of_propagate_archdata()` recursively copies controller metadata to descendants, so incorrect bus archdata at the parent propagates widely.
