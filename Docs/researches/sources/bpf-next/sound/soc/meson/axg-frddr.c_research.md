# Research: sources/bpf-next/sound/soc/meson/axg-frddr.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-frddr.c`
- Purpose: Playback frontend FIFO driver for AXG/G12A/SM1, adding output-routing DAPM controls on top of generic AXG FIFO DMA support.
- Important symbols: `axg_frddr_dai_hw_params()` trims effective FIFO depth for latency; `g12a_frddr_dai_prepare()` resets read pointer using `FIFO_INIT_ADDR`; multiple DAPM topologies model AXG single-sink vs G12A/SM1 multi-source routing.
- Dependencies/integration: Uses `axg_fifo_probe()` with SoC-specific `axg_fifo_match_data`; register layout differences are encoded in DAPM controls and component definitions.
- Risks/study notes: G12A/SM1 expose three independently enabled output selections; routing bugs may stem from CTRL0 vs CTRL2 differences. Legacy naming is enabled, so userspace-visible DAI names stay stable.
