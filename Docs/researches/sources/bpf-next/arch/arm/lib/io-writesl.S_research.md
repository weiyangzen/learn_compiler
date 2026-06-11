# Research: sources/bpf-next/arch/arm/lib/io-writesl.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-writesl.S`
Implements `__raw_writesl`, writing 32-bit words from memory to an MMIO port, with aligned bulk stores and misaligned-source reconstruction by shifting adjacent words together. Integration is the driver PIO/MMIO longword output helper.
