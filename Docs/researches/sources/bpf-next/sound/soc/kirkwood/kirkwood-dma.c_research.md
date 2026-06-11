# Research: sources/bpf-next/sound/soc/kirkwood/kirkwood-dma.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/kirkwood/kirkwood-dma.c`
Purpose: PCM/DMA component for Kirkwood-family audio, handling runtime constraints, DMA window setup, IRQ-driven period elapsed, and managed buffer allocation.

Important symbols/configuration: `struct kirkwood_dma_data` is retrieved from the CPU DAI; `kirkwood_dma_irq()` handles byte-count interrupts and error causes; `kirkwood_dma_conf_mbus_windows()` programs DRAM windows; component callbacks include `open`, `close`, `hw_params`, `prepare`, `pointer`, and `pcm_new`. Exported component descriptor is `kirkwood_soc_component`.

Dependencies/integration: depends on MMIO register definitions from `kirkwood.h`, Marvell MBUS DRAM info, and ALSA PCM/component APIs. The CPU DAI driver stores the shared private state used here.

Risks/study notes: MBUS window setup uses a less-than comparison on upper address bits and writes the last matching chip-select, so address-decoding assumptions matter. IRQs are requested lazily on first open and freed after the last stream closes. The pointer comes from hardware byte counters, so wrap behavior relies on ALSA’s normal ring-buffer interpretation.
