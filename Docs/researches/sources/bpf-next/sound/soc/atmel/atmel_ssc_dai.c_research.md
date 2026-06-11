# Research: sources/bpf-next/sound/soc/atmel/atmel_ssc_dai.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel_ssc_dai.c`
Purpose: core Atmel SSC CPU-DAI implementation shared by multiple board drivers, with either PDC or DMAengine PCM backend registration. Important symbols are the static per-controller tables (`ssc_dma_params`, `ssc_info`), the shared IRQ dispatcher, clock/rate rule logic, `atmel_ssc_hw_params()` register synthesis for I2S/Left-J/DSP_A, and exported `atmel_ssc_set_audio()/put_audio()`; dependencies are the SSC framework plus `atmel-pcm.*`. Risks/study notes: it relies on global mutable state indexed by SSC id, mixes auto-derived and forced clock dividers, and only supports a narrow subset of DAI formats, so changes here can affect many machine drivers.
