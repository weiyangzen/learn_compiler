# Research: sources/bpf-next/sound/soc/tegra/tegra_audio_graph_card.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_audio_graph_card.c`
- Purpose: Tegra machine driver built on the generic audio-graph/simple-card utilities instead of hardcoded codec tables.
- Important symbols: `need_clk_update()` limits PLL retuning to CPU DAIs whose driver name contains `"I2S"`, `"DMIC"`, or `"DSPK"`; `tegra_audio_graph_update_pll()` picks `PLLA`/`PLLA_OUT0` rates per sample-rate family and halves `plla_out0` if BCLK would require a divider above `128`; `tegra_audio_graph_hw_params()` updates clocks then defers to `simple_util_hw_params()`.
- Dependencies: `sound/graph_card.h` simple-util/audio-graph framework, clock API, OF match data providing `struct tegra_audio_cdata`.
- Integration role: Registers `tegra-audio-graph-card` for newer graph-described Tegra boards; probe allocates `tegra_audio_priv`, installs card ops/probe callback, and lets `audio_graph_parse_of()` build the topology.
- Risks: `need_clk_update()` relies on substring matches in driver names, which is brittle; only listed sample rates are accepted; divider workaround is documented as primarily for I2S minimum-clock cases.
- Study notes: SoC data varies by chip generation (`tegra210`, `186`, `238`, `264`) mainly in PLLA source rates, while `PLLA_OUT0` targets stay at 49.152/45.1584 MHz.
