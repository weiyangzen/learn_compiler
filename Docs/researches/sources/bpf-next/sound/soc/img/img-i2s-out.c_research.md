# Research: sources/bpf-next/sound/soc/img/img-i2s-out.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/img-i2s-out.c`
- Purpose: DMAengine-backed playback-side CPU DAI driver for IMG I2S output hardware with adjustable reference clocking, multiple I2S lanes, and reset-based stop handling.
- Important symbols: `struct img_i2s_out` adds `clk_ref`, `force_clk_active`, reset handle, active-channel tracking, and suspend state; `img_i2s_out_hw_params()` chooses between 256x and 384x reference-clock divisors and enables only the required output lanes; `img_i2s_out_set_fmt()` maps ASoC clock/master/inversion/format fields to core and channel registers; `img_i2s_out_reset()` reapplies a sanitized control state around reset.
- Dependencies: requires `img,i2s-channels`, reset `rst`, clocks `sys` and `ref`, runtime PM, and DMAengine PCM. Supports only `SNDRV_PCM_FORMAT_S32_LE`.
- Integration role: CPU playback endpoint for IMG multichannel I2S output blocks, exposing up to `max_i2s_chan * 2` PCM channels.
- Risks: clock-rate selection is best-effort and another driver may reject `clk_set_rate()`, so the code rereads the effective clock and adapts register bits. Reset behavior preserves some state but drops data path enable, which affects pause/stop semantics.
- Study notes: `force_clk_active` comes from `SND_SOC_DAIFMT_CONT`; this is one of the clearer examples of ASoC clock-mode bits influencing persistent hardware clock gating behavior.
