# Research: sources/bpf-next/sound/soc/meson/aiu-fifo-i2s.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-fifo-i2s.c`
- Purpose: I2S playback FIFO specialization on top of the generic AIU FIFO helper.
- Important symbols: `fifo_i2s_pcm` runtime capabilities, `aiu_fifo_i2s_trigger()` with I2S reset pulse on start-like commands, `aiu_fifo_i2s_hw_params()` programming sample width and IRQ periodicity.
- Dependencies/integration: Wraps generic helpers from `aiu-fifo.c`; bound into `aiu.c` as the `I2S FIFO` CPU DAI.
- Risks/study notes: The code manually asserts `AIU_I2S_MISC_FORCE_LEFT_RIGHT` following vendor behavior even though many SoCs already default it, so format bugs may cluster here if vendor assumptions differ across revisions.
