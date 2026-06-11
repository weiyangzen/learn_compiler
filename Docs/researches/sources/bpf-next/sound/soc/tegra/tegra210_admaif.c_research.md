# Research: sources/bpf-next/sound/soc/tegra/tegra210_admaif.c

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_admaif.c`
- Purpose: ASoC ADMAIF front-end driver for Tegra210/Tegra186/Tegra264. It exposes one DAI per ADMAIF channel, sets up DMA FIFO addresses, programs CIF/packing format, and toggles channel enable/reset around PCM triggers.
- Important symbols/config: `CH_REG`/`CH_TX_REG`/`CH_RX_REG` compute per-channel register addresses; `REG_DEFAULTS` and `ADMAIF_REG_DEFAULTS` generate regcache defaults; `tegra_admaif_wr_reg`/`rd_reg`/`volatile_reg` define the regmap access window from SoC metadata; `tegra_admaif_hw_params()` maps ALSA format to CIF bits and pack mode; `tegra_admaif_start()`/`stop()` drive enable, status polling, and soft reset.
- Dependencies/integration: Uses `regmap`, runtime PM/regcache, `snd_dmaengine_pcm_trigger`, `tegra_set_cif`/`tegra264_set_cif` from `tegra_cif.h`, DMA helpers from `tegra_pcm.h`, and bandwidth management via `tegra_isomgr_adma_setbw()`/register/unregister. `of_match` selects SoC-specific channel counts, register bases, component drivers, and DAI tables.
- Risks: `tegra_admaif_set_pack_mode()` return value is ignored in `hw_params()`. Probe assumes `dma-names` is ordered as capture/playback pairs per channel; a DT mismatch breaks channel setup. The driver starts with regcache in cache-only mode and writes `GLOBAL_ENABLE` before runtime PM is enabled, so studying resume/sync ordering is important when debugging first-use behavior.
- Study notes: Mixer controls only cache mono/stereo conversion choices in RAM; hardware sees them when `hw_params()` programs the CIF. The DAI/control arrays scale mechanically from 10 to 20 to 32 channels, making this file mostly a template parameterized by `tegra_admaif_soc_data`.
