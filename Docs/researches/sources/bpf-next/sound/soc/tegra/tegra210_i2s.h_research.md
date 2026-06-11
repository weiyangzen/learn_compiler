# Research: sources/bpf-next/sound/soc/tegra/tegra210_i2s.h

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_i2s.h`
- Purpose: Register, bitfield, and state definitions for the I2S driver across Tegra210 and Tegra264.
- Important symbols/config: RX/TX/global register maps for both SoCs, control/timing/reset bit definitions, FIFO depth and default threshold, slot-mask defaults, per-SoC TX/control offsets, and `struct tegra_i2s_soc_data` / `struct tegra210_i2s`.
- Dependencies/integration: The `.c` file uses `soc_data` to hide Tegra264 layout differences while reusing the same control flow. The state struct tracks DT-derived client conversion, mixer-controlled mono/stereo conversion, loopback, BCLK ratio, slot masks, and cached DAI format.
- ABI/binary relevance: Offsets like `TEGRA264_I2S_TX_OFFSET` and `TEGRA264_I2S_CTRL_OFFSET` are essential to understand why the same logic can target two different register layouts safely.
- Study notes: `I2S_RX_PATH`/`I2S_TX_PATH` index the software-cached conversion settings, which explains why the driver has separate playback and capture conversion controls even though both eventually program CIF registers.
