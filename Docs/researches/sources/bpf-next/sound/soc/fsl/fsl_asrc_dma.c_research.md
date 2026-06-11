# Research: sources/bpf-next/sound/soc/fsl/fsl_asrc_dma.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_asrc_dma.c`
- Purpose: DMAengine-backed PCM component for ASRC ASoC use. It allocates per-stream `fsl_asrc_pair` objects, requests DMA channels, configures FE/BE DMA, and implements PCM callbacks.
- Important symbols: `snd_imx_hardware` PCM capability template; `fsl_asrc_dma_hw_params()` sets up both the ASRC-facing FE DMA and the real backend DEV_TO_DEV DMA; `fsl_asrc_dma_prepare_and_submit()` prepares cyclic descriptors; exported `fsl_asrc_component`.
- Dependencies: `fsl_asrc_common.h`, DMAengine PCM helpers, `imx-dma.h`, ASoC DPCM iteration, and the `struct fsl_asrc` hook table supplied by `fsl_asrc.c`.
- Integration role: bridges the abstract ASRC pair with ALSA PCM runtime. It is the component registered by `fsl_asrc.c`, while DAI ops remain in the core file.
- Risks: startup uses a temporary dummy pair and dummy DMA channel to refine hwparams, then requests real resources later; FE/BE DPCM discovery assumes one relevant backend path; DEV_TO_DEV setup branches on EDMA vs legacy SDMA and depends on backend `dma_data` correctness.
- Study notes: the directional indexing is easy to misread because FE uses `pair->dma_chan[!dir]` and BE uses `pair->dma_chan[dir]`; follow one playback path carefully before reading capture.
