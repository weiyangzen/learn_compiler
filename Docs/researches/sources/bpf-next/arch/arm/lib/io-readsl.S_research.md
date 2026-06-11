# Research: sources/bpf-next/arch/arm/lib/io-readsl.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-readsl.S`
Implements `__raw_readsl`, reading 32-bit MMIO words into memory, with a fast aligned path and byte-rotation reconstruction for unaligned destination buffers. This is the longword block-input helper for drivers.
