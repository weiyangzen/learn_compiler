# Research: sources/bpf-next/sound/soc/fsl/fsl_dma.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_dma.c`
- Purpose: legacy Freescale Elo DMA ALSA PCM driver for SSI-based audio, using controller-specific link descriptors rather than generic DMAengine.
- Important symbols: `struct dma_object` stores per-channel hardware context and embeds the component driver; `struct fsl_dma_private` stores per-substream descriptor ring state; `fsl_dma_open()` allocates two link descriptors and programs chaining mode; `fsl_dma_hw_params()` sets sample-size-dependent SSI register offsets and DMA mode; `fsl_dma_isr()` advances periods and updates descriptor pointers.
- Configuration surface: DT compatible `"fsl,ssi-dma-channel"`; the probe scans DT to find the parent `"fsl,mpc8610-ssi"` node and reads `fsl,fifo-depth` if present.
- Dependencies: `fsl_dma.h` for controller layout/macros, `fsl_ssi.h` for STX/SRX offsets, big-endian MMIO helpers, ALSA PCM/component APIs, and OF address/IRQ parsing.
- Integration role: platform PCM implementation for older Freescale SoCs where audio DMA is tied closely to SSI and the Elo DMA controller.
- Risks: only one substream may use a channel at a time via `dma->assigned`; DT discovery is reverse-scanned through all SSI nodes; packed 24-bit samples are unsupported because the DMA hardware only transfers 1/2/4/8-byte widths; the code assumes big-endian register access throughout.
- Study notes: the two-link ping-pong design is central. The driver keeps ALSA’s contiguous ring buffer while recycling only two DMA link descriptors and retargeting them as periods complete.
