# Research: sources/bpf-next/sound/soc/meson/axg-fifo.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-fifo.c`
- Purpose: Common AXG/G12A FIFO platform logic shared by playback (`frddr`) and capture (`toddr`) style frontends.
- Important symbols: `axg_fifo_pcm_open/close/hw_params/trigger/pointer`, generic threaded IRQ handler, `struct axg_fifo_match_data` with threshold field description, and `axg_fifo_probe()` creating regmap/clock/reset/IRQ state.
- Dependencies/integration: Lower layer under `axg-frddr.c` and likely `axg-toddr.c`; uses regmap-field for SoC-specific threshold bits.
- Risks/study notes: FIFO threshold is chosen as `min(period/2, fifo->depth/2)`, which is latency-oriented but may behave differently with very small periods. Missing `amlogic,fifo-depth` falls back to 256 bytes with a warning, so old DTs may work but suboptimally.
