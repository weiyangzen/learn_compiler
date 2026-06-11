# Research: sources/bpf-next/sound/soc/tegra/tegra_pcm.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_pcm.c`
- Purpose: Tegra DMAengine PCM support layer reused by Tegra ASoC CPU DAIs.
- Important symbols: `tegra_pcm_hardware` constrains period/buffer sizes; `tegra_pcm_platform_register*()` wrap DMAengine PCM registration; `tegra_pcm_open()` requests DMA channel by DAI-provided `chan_name`, applies period-byte step constraint of 8, and sets `wait_time = 500`; `tegra_pcm_hw_params()` translates ALSA params into `dma_slave_config`; `tegra_pcm_new()` allocates a fixed WC DMA buffer and works around old DTs with `iommus` on the top-level sound node.
- Dependencies: DMAengine PCM helpers, DMA mapping, ASoC runtime/DAI APIs.
- Integration role: Common PCM backend for Tegra CPU drivers such as `tegra30_i2s.c`, which pass channel names and DMA addresses into this layer.
- Risks: `tegra_pcm_open()` returns `-ENODEV` on DMA request failure without preserving detailed error; playback/capture hardcode 4-byte bus width and `maxburst = 8` in hw_params.
- Study notes: registration-with-channel-names sets `config->dma_dev = dev->parent`, not the card/DAI device itself.
