# Research: sources/bpf-next/sound/soc/au1x/dma.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/dma.c`
- Purpose: legacy PCM DMA component for Au1000/Au1500/Au1100 audio blocks using the older Au1000 DMA engine.
- Important symbols: `struct pcm_period` forms a circular linked list of buffer periods; `struct audio_stream` stores the active DMA channel and period ring; `au1000_dma_interrupt()` flips between DMA buffer 0 and 1 and refills the just-completed half.
- Dependencies/integration: obtains per-stream DMA IDs from the CPU DAI and uses Au1000-specific DMA APIs such as `request_au1000_dma()`, `set_dma_addr0/1()`, and `get_dma_residue()`.
- Risks: uses `virt_to_phys(runtime->dma_area)` on the PCM buffer, so it assumes direct/compatible memory mapping rather than generic DMA addresses; pointer calculation is residue-based and has an explicit `-1` fixup, which suggests edge-case fragility.
- Study notes: unlike `dbdma2.c`, this driver builds a software circular list of all ALSA periods and feeds them through the legacy double-buffer DMA hardware.
