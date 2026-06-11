# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_1_regs.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_1_regs.h`
- Purpose: auto-generated MMIO addresses for Goya DMA channel 1.
- Important symbols: the layout mirrors channel 0 almost exactly, from `CFG0` through `MEM_INIT_BUSY`, but at base `0x409000`.
- Integration role: provides the per-channel address bank for the second DMA engine instance; code can often reuse channel-0 masks/protocol with channel-specific addresses.
- Dependencies: no channel-1 mask header is shown here, so the visible subset suggests channel 0 masks may be reused because both blocks share the `DMA_CH` prototype.
- Risks: consumers must not assume the absence of a dedicated mask header means different semantics; the naming and layout strongly imply same-field encoding, but that contract comes from the shared prototype, not this file alone.
- Study notes: comparing this file with channel 0 is useful for deriving per-channel stride (`0x8000`) across DMA instances.
