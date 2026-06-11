# Research: sources/bpf-next/sound/soc/tegra/tegra20_spdif.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_spdif.c`
- Purpose: Playback-oriented Tegra20 SPDIF controller driver with runtime PM, DMA hookup, audio-clock selection, and fixed-parent-rate filtering for coexistence with shared audio PLL users.
- Key symbols/config: `hw_params()` only accepts `S16_LE`, sets packed 16-bit mode, picks FIFO trigger level, maps common sample rates to exact SPDIF clock targets up to `192 kHz`, and warns if the resulting clock differs; `trigger()` only enables/disables TX; probe uses devm runtime PM and Tegra PCM registration.
- Integration/risks/study notes: Depends on `tegra20_spdif.h`, reset, `"out"` clock, regmap, and Tegra PCM helpers; the DAI advertises only `32/44.1/48 kHz` playback while `hw_params()` contains cases through `192 kHz`, so either capabilities are intentionally constrained or the exposed caps lag the implementation.
