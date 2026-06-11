# Research: sources/bpf-next/sound/soc/tegra/tegra20_i2s.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_i2s.c`
- Purpose: Tegra20 I2S controller driver with runtime PM, DMAengine hookup, DAI format programming, clock derivation, and optional rate filtering for fixed-parent-clock deployments.
- Key symbols/config: `tegra20_i2s_set_fmt()` maps ASoC clock/provider and protocol flags into controller bits; `hw_params()` chooses sample width, packed FIFO mode, sets `clk_i2s = rate * channels * bits * 2`, programs timing/attention levels, and `trigger()` toggles FIFO1/FIFO2 enable; startup may add a dynamic rate constraint using the parent clock.
- Integration/risks/study notes: Depends on `tegra20_i2s.h`, runtime PM, reset, regmap, DMAengine PCM, and DT property `nvidia,fixed-parent-rate`; the DAI template advertises only `S16_LE` even though `hw_params()` has explicit `S24_LE`/`S32_LE` handling, which is a visible capability mismatch worth checking.
