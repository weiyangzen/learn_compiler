# Research: sources/bpf-next/sound/soc/meson/aiu-fifo-spdif.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-fifo-spdif.c`
- Purpose: SPDIF playback FIFO specialization on top of the generic AIU FIFO helper.
- Important symbols: DCU enable/disable in `fifo_spdif_dcu_enable()`, trigger hook that mirrors FIFO trigger state into the DCU, and `fifo_spdif_hw_params()` which sets linear PCM mode plus period-byte IRQ pacing.
- Dependencies/integration: Uses generic AIU FIFO infra and feeds the SPDIF encoder path registered in `aiu.c`.
- Risks/study notes: `fifo->fifo_block` is set to `1` in probe despite `fifo_spdif_pcm.period_bytes_min` being 8; that is likely intentional because the generic FIFO address arithmetic uses burst bytes, but it is worth tracking when debugging alignment/IRQ cadence.
