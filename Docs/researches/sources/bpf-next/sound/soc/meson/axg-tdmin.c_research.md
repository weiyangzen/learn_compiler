# Research: sources/bpf-next/sound/soc/meson/axg-tdmin.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-tdmin.c`
- Purpose: AXG/G12A/SM1 TDM input formatter driver built on the shared formatter framework.
- Important symbols: `axg_tdmin_prepare()` maps DAI format into skew/I2S-mode/ws-invert/slot-width bits and programs per-lane masks; DAPM graph exposes 16 selectable input lanes through `SRC SEL`, then `DEC`, then `OUT`.
- Dependencies/integration: Provides an `axg_tdm_formatter_driver` to `axg_tdm_formatter_probe()`, and discovers the active backend `axg_tdm_stream` by walking source DAPM paths.
- Risks/study notes: Stream discovery is recursive over DAPM source paths; routing mistakes can yield `NULL` streams only at power-up time. Format handling explicitly supports I2S, DSP_A/B, and left-justified cases via skew rules; unsupported formats fail in `prepare()`.
