# Research: sources/bpf-next/sound/soc/codecs/88pm860x-codec.c

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/codecs/88pm860x-codec.c`
- Purpose: full ASoC codec driver for Marvell 88PM860x audio: two DAIs (PCM/I2S), mixer TLVs, DAPM widgets/routes, bias/power sequencing, mute control, and headset/mic/short-detect IRQ reporting.
- Key symbols/config: `struct pm860x_priv` and `struct pm860x_det` hold clocking, regmap/I2C, and jack state; custom control handlers `snd_soc_get/put_volsw_*` implement sidetone/output gain encoding; event hooks `pm860x_rsync_event()` and `pm860x_dac_event()` synchronize RSYNC-domain writes and DAC mute/unmute sequencing.
- Integration/risks/study: depends on MFD `88pm860x` helpers/regmaps, four IRQ resources from the platform device, and machine drivers calling exported `pm860x_hs_jack_detect()` / `pm860x_mic_jack_detect()`. Important risk: `pm860x_component_handler()` only calls `snd_soc_jack_report()` when a positive bit is present, so unplug/clear transitions are not explicitly reported here; also this file’s local `REG_SHORTS` definition (`0xeb`) disagrees with `PM860X_SHORTS` in the header (`0x3b`).
