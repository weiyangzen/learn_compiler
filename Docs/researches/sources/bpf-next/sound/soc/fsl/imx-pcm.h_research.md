# Research: sources/bpf-next/sound/soc/fsl/imx-pcm.h

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-pcm.h`
- Purpose: common i.MX PCM helper header exposing DMA/FIQ init APIs and shared buffer-size constants.
- Important symbols: `IMX_SSI_DMABUF_SIZE`, `IMX_DEFAULT_DMABUF_SIZE`, `struct imx_pcm_fiq_params`, and config-gated inline stubs for `imx_pcm_dma_init()` / `imx_pcm_fiq_init()/exit()`.
- Dependencies/integration: included by SSI/PCM backends; ties FIQ init to DMA params structures from DMAengine ASoC.
- Risks/study notes: `IMX_SSI_DMABUF_SIZE` is part of the FIQ contract, not just a tunable default.
