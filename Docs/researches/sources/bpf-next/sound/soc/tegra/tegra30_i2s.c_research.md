# Research: sources/bpf-next/sound/soc/tegra/tegra30_i2s.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra30_i2s.c`
- Purpose: ASoC CPU-DAI/platform driver for Tegra30/Tegra124 I2S, handling register programming, runtime PM, AHUB FIFO routing, DMA hookup, and DAI registration.
- Important symbols: `tegra30_i2s_set_fmt()` maps ASoC DAIFMT to `TEGRA30_I2S_CTRL`; `tegra30_i2s_hw_params()` only accepts 2-channel `S16_LE`, computes `i2sclock = rate * channels * sample_size * 2`, programs `TIMING`, CIF, and `OFFSET`; `tegra30_i2s_trigger()` toggles AHUB FIFOs plus TX/RX transfer-enable bits; `tegra30_i2s_set_tdm()` programs slot masks/count and forces minimum FSYNC width.
- Dependencies: Linux clock/regmap/PM/device-tree APIs; Tegra AHUB helpers such as `tegra30_ahub_allocate_*fifo()`, `tegra30_ahub_set_rx_cif_source()`, `tegra30_ahub_enable_*fifo()`, and SoC-specific CIF programming callbacks from `tegra30_i2s_soc_data`.
- Integration role: Binds on `"nvidia,tegra30-i2s"` / `"nvidia,tegra124-i2s"`, allocates AHUB FIFOs using DT `nvidia,ahub-cif-ids`, registers a single DAI plus DMAengine PCM platform, and exposes playback/capture DMA channels to the common Tegra PCM layer.
- Risks: format support is intentionally narrow (`S16_LE`, stereo, 8-96 kHz); `pm_runtime_get_sync()` return values are ignored in `set_fmt()`/`set_tdm()`; capture/playback routing uses `set_rx_cif_source()` in both directions, so AHUB API semantics matter; error path overwrites DAI registration failure with `-ENOMEM`.
- Study notes: runtime suspend caches registers and gates `clk_i2s`; resume re-enables the clock then `regcache_sync()`s. Playback start enables AHUB FIFO before `XFER_EN_TX`; capture stop disables `XFER_EN_RX` before turning off the FIFO.
