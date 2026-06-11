# Research: sources/bpf-next/sound/soc/fsl/fsl_asrc_m2m.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_asrc_m2m.c`
- Purpose: memory-to-memory ASRC converter exposed through ALSA compress APIs and `dma_buf`. It allocates staging buffers, exports them, configures pair/DMA resources, runs one-shot conversions, and handles PM suspend/resume.
- Important symbols: `asrc_m2m_device_run()` is the conversion engine; `asrc_dmaconfig()` builds SG DMA transfers for input/output; `fsl_asrc_m2m_comp_*` implement compress stream lifecycle; `fsl_asrc_m2m_init()` registers an `snd_card` and compress device.
- Dependencies: `fsl_asrc_common.h`, compress offload APIs, `dma_buf`, DMAengine, runtime PM, and the hardware hooks supplied by `struct fsl_asrc`.
- Integration role: second consumer of the ASRC core besides ASoC PCM. It uses the same pair abstraction and MMIO programming but presents a completely different userspace interface.
- Risks: conversion output sizing is estimated (`m2m_calc_out_len`) then adjusted by draining residual FIFO, so edge cases depend on correct watermark/FIFO behavior; task creation exports dma-bufs before pair request/prepare completes; `task_stop()` is a no-op, so cleanup relies on `task_free()`.
- Study notes: the M2M path always forces ideal-ratio mode in `m2m_prepare()` by setting `INCLK_NONE` and `OUTCLK_ASRCK1_CLK`. Also note how suspend forcibly completes pending DMA to unblock waiters.
