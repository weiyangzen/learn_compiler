# Research: sources/bpf-next/sound/soc/tegra/tegra210_i2s.c

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_i2s.c`
- Purpose: ASoC driver for Tegra I2S controllers on Tegra210 and Tegra264. It handles DAI format selection, bit clock programming, CIF conversion, TDM slot masks, FIFO thresholds, and DAPM-based reset/enable sequencing.
- Important symbols/config: `tegra210_i2s_set_fmt()` maps ASoC DAI format/provider/inversion flags onto hardware control bits and data offset rules; `tegra210_i2s_set_timing_params()` computes BCLK, channel bit count, and TDM slot programming; `tegra210_i2s_sw_reset()` preserves/restores CIF and control registers across per-stream soft reset; `tegra210_parse_client_convert()` reads DT graph endpoint conversion hints and overrides client channels/sample format.
- Dependencies/integration: Uses `clk_i2s` and optional `clk_sync_input`, `regmap`, `simple_card_utils` graph parsing, and `tegra_set_cif`/`tegra264_set_cif`. The driver registers CIF-facing and DAP-facing DAIs and participates in AHUB routing through the standard XBAR route names.
- Risks: The playback conversion control labels appear swapped in `tegra210_i2s_controls`: “Playback Stereo To Mono” is wired to the mono-to-stereo getters/setters and vice versa. Probe mutates the shared `tegra210_i2s_dais[]` template for every instance, which is common in older ASoC drivers but makes per-instance capability differences easy to miss. Right-justified mode depends on `bclk_ratio`/sample size to set data offset later in `hw_params()`, so format bugs can look like timing bugs.
- Study notes: Tegra264 is not just “more channels”; it shifts TX/global register bases, widens slot masks to 32 bits, changes FSYNC-width field placement, and adds FIFO access-mode/PIO-status registers, all abstracted through `tegra_i2s_soc_data`.
