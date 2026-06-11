# Research: sources/bpf-next/drivers/dma/mmp_tdma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mmp_tdma.c`
- Purpose: Marvell two-channel DMA driver aimed at cyclic slave transfers for audio/SSP-like use cases, backed by SRAM descriptors from a `gen_pool`.
- Important symbols: `mmp_tdma_desc` is a 4-word hardware descriptor; `mmp_tdma_prep_dma_cyclic()` allocates a circular descriptor array in SRAM, fills `nxt_desc` as a ring, and stores buffer/period metadata for residue; `mmp_tdma_config_chan()` encodes burst and sample-size policy differently for `MMP_AUD_TDMA` versus `PXA910_SQU`.
- Dependencies/integration: uses OF match data to choose controller type, optional shared/per-channel IRQs, OF DMA xlate by explicit channel ID, and a DT `asram` pool; exports cyclic slave DMA plus pause/resume/terminate.
- Risks/study notes: `mmp_tdma_tx_submit()` returns `0` and never assigns a DMA cookie, which breaks normal dmaengine completion tracking; `mmp_tdma_probe()` calls `dmaenginem_async_device_register()` as spelled here, which is an obvious compile-time/API typo unless a matching symbol exists elsewhere; remove path only frees OF controller registration and does not unregister the dmaengine device.
