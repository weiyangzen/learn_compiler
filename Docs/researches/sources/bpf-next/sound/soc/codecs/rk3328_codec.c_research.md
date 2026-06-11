# Research: sources/bpf-next/sound/soc/codecs/rk3328_codec.c

Source group: `group-004302-1e064384db68`
Grouped report: `Docs/researches/groups/group-004302-1e064384db68_research.md`

## `sources/bpf-next/sound/soc/codecs/rk3328_codec.c`
- Purpose: simple RK3328 codec driver focused on DAC/headphone playback power sequencing, I2S format setup, and depop/mute handling.
- Important symbols/config: `struct rk3328_codec_priv`, reg defaults, `rk3328_set_dai_fmt()`, `rk3328_codec_{power_on,power_off,open_playback,close_playback}()`, startup/shutdown hooks, `spk-depop-time-ms`, optional `mute` GPIO, GRF writes enabling `i2s_acodec_en`.
- Dependencies/integration: MMIO `regmap`, Rockchip GRF syscon, `mclk`/`pclk`, `rk3328_codec.h`, and ALSA DAI registration via `devm_snd_soc_register_component()`.
- Risks: DAI advertises capture, but visible code only configures playback DAC state; `.startup`/`.shutdown` run playback open/close sequences for any substream; there is no platform remove path to disable prepared clocks, so removal/unbind lifecycle is questionable.
- Study notes: playback sequencing is table-driven (`playback_open_list`, `playback_close_list`), which is the easiest entry point for hardware bring-up or pop-noise debugging.
