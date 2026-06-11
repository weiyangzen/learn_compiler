# Research: sources/bpf-next/sound/soc/renesas/rz-ssi.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/renesas/rz-ssi.c`
- Purpose: ASoC CPU DAI/component driver for Renesas RZ/G2L SSIF-2, supporting I2S playback/capture with DMA when available and PIO fallback otherwise.
- Important symbols: `struct rz_ssi_priv` holds MMIO/clock/reset/IRQ/DMA/full-duplex state; `struct rz_ssi_stream` tracks ALSA substream, DMA ring positions, FIFO size, and transfer function; register helpers (`rz_ssi_reg_*`) centralize bitfield access.
- Core flow: `rz_ssi_dai_hw_params()` validates 16/24/32-bit stereo, caches duplex params, soft-resets, and programs clocks via `rz_ssi_clk_setup()`; `rz_ssi_dai_trigger()` initializes stream state, configures DMA or PIO, prequeues transfers, then calls `rz_ssi_start()`.
- Dependencies/integration: Uses ALSA SoC core, dmaengine, runtime PM, reset control, platform IRQs, and DT-compatible `"renesas,rz-ssi"`; `devm_snd_soc_register_component()` exposes one DAI named `"rz-ssi-dai"`.
- Duplex handling: Hardware can do full duplex but reset/error recovery is shared, so the driver caches identical HW params and synchronizes `TEN`/`REN` start via `dup.one_stream_triggered`.
- Risks/study notes: `rz_ssi_pointer_update()` assumes period-sized DMA completions and buffer positions stay exact; error IRQ path stops, refills, and restarts streams, so underrun/overrun recovery is central to behavior; DMA fallback logic only downgrades after `dmaengine_slave_config()` failure, not on later descriptor failures.
