# Research: sources/bpf-next/sound/soc/bcm/bcm63xx-pcm-whistler.c

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/bcm/bcm63xx-pcm-whistler.c`
- Purpose: Broadcom BCM63xx ASoC PCM platform for the Whistler I2S block; owns ALSA PCM callbacks, fixed DMA buffer setup, and the shared IRQ-driven descriptor feed/consume loop.
- Key symbols/config: `bcm63xx_pcm_hardware` limits playback/capture to `S32_LE`, 32-byte alignment, up to 128 KiB buffer; `struct i2s_dma_desc` tracks current descriptor state; `struct bcm63xx_runtime_data` carries pointer state for `bcm63xx_pcm_pointer()`.
- Integration/risks/study: depends on `bcm63xx-i2s.h`, `regmap`, `snd_soc_*`, and a `struct bcm_i2s_priv` supplied by the CPU DAI driver; `pcm_new` stores playback/capture `substream` pointers for the ISR. `trigger()` does not handle `RESUME`/`PAUSE_RELEASE`, ISR assumes substream pointers are valid, and `pointer()` is driven only by IRQ-updated `dma_addr_next`, so missed/late IRQs can skew ALSA position reporting.
