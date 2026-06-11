# Research: sources/bpf-next/sound/soc/atmel/atmel-pcm.h

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-pcm.h`
Purpose: shared contract between SSC DAI code and the PDC/DMA PCM backends. Important symbols are `struct atmel_pdc_regs`, `struct atmel_ssc_mask`, `struct atmel_pcm_dma_params`, raw `ssc_readx/writex` macros, and the conditional registration stubs; integration-wise this is the narrow ABI for passing SSC register layout, error masks, and DMA callbacks across files. Study note: it deliberately exposes low-level raw register access and callback wiring rather than hiding them behind helpers.
