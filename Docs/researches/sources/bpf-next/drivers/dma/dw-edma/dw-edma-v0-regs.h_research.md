# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-regs.h

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-regs.h`
- Binary/register layout header for eDMA v0: defines masks, packed register structs for global/channel/legacy/unrolled modes, and packed LL/LLP entry formats consumed by hardware.
- Important content includes `struct dw_edma_v0_regs`, `struct dw_edma_v0_ch_regs`, `struct dw_edma_v0_lli`, and mask fields for interrupt status, viewport selection, channel count, and MSI data packing.
- Integration role: this is the authoritative memory map used by both runtime programming and debugfs, so it is directly ABI-relevant to MMIO and LL memory.
- Risk: packed register structs and comment offsets must stay exact; any compiler/layout mismatch or stale offset comment complicates hardware bring-up and crash forensics.
