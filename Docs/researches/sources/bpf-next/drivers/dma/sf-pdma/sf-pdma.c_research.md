# Research: sources/bpf-next/drivers/dma/sf-pdma/sf-pdma.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/sf-pdma/sf-pdma.c`
- Purpose: SiFive/Microchip platform DMAEngine driver implementing memory-to-memory copy using per-channel MMIO registers and virt-dma descriptors.
- Important symbols/configuration: quirk `PDMA_QUIRK_NO_STRICT_ORDERING`; fallback `readq`/`writeq`; channel/tasklet machinery around `sf_pdma_desc`, `sf_pdma_chan`, and `sf_pdma`; descriptor reuse enabled on the DMAEngine device.
- Dependencies: `sf-pdma.h`, DMAEngine/virt-dma, DT `dma-channels`, platform IRQs, optional compatible-specific quirks from match data.
- Integration role: `sf_pdma_probe()` sizes channel array from DT, maps registers, installs per-channel done/error IRQ pairs, initializes DMAEngine memcpy capability, and registers an OF DMA controller using channel IDs. Submit path is `prep_dma_memcpy -> issue_pending -> program registers -> IRQ/tasklet completion`.
- Risks: only memcpy is advertised even though slave config storage exists; `sf_pdma_errbh_tasklet()` invokes the descriptor callback directly on final failure but does not visibly remove/complete/free the descriptor there; partial completion handling rewrites current descriptor addresses/size from hardware residue and resubmits.
- Study notes: done IRQ distinguishes full completion (`residue == 0`) from partial progress and reissues remaining bytes; Microchip MPFS disables strict ordering via compatible data.
