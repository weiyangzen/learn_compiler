# Research: sources/bpf-next/sound/soc/img/img-i2s-in.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/img-i2s-in.c`
- Purpose: DMAengine-backed capture-side CPU DAI driver for IMG I2S input hardware, with per-channel register programming, runtime PM, and saved register state across suspend.
- Important symbols: `struct img_i2s_in` tracks MMIO bases, sys clock, DMA config, active/max channels, and suspend snapshots; `img_i2s_in_hw_params()` derives frame size and packing/filter bits from format and channel count; `img_i2s_in_set_fmt()` programs inversion/left-right delay behavior; `img_i2s_in_dma_prepare_slave_config()` scales `src_maxburst` with active I2S channel pairs.
- Dependencies: needs DT property `img,i2s-channels`, clock `sys`, optional reset `rst`, generic DMAengine PCM registration, and runtime PM helpers.
- Integration role: CPU capture endpoint for multi-lane I2S input blocks. It exposes a single capture DAI whose maximum channel count is derived from DT.
- Risks: register layout depends on `max_i2s_chan_pow_2` to find the per-channel window; wrong DT sizing would corrupt addressing. `set_fmt()` and `hw_params()` temporarily disable active channels and assume clocked register access via runtime PM.
- Study notes: the driver models “channels” as stereo I2S lanes. PCM channel count is divided by two to derive active hardware channels, which is the key mapping to keep in mind.
