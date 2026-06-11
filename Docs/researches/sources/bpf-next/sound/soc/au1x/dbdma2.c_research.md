# Research: sources/bpf-next/sound/soc/au1x/dbdma2.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/dbdma2.c`
- Purpose: DMAengine-like PCM component for Au12x0/Au1550 PSC audio using Alchemy descriptor-based DMA.
- Important symbols: `struct au1xpsc_audio_dmadata` tracks the DB-DMA channel, queued period ring state, and current stream position; TX/RX callbacks advance period state and immediately queue the next descriptor.
- Dependencies/integration: expects DMA IDs from the CPU DAI via `snd_soc_dai_get_dma_data`; allocates a 2-descriptor hardware ring and reconfigures descriptor width based on sample MSBs.
- Risks: 24-bit samples are silently widened to 32-bit DMA width; ring allocation is fixed to two descriptors regardless of ALSA period count, so the driver relies on callback refill cadence; direct use of `params->msbits` reflects older kernel-internal style.
- Study notes: `prepare()` seeds exactly two periods into hardware, then the ISR-based refill loop keeps the circular ALSA buffer moving.
