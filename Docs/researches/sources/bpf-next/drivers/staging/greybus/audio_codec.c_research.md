# Research: sources/bpf-next/drivers/staging/greybus/audio_codec.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_codec.c`
- Purpose: ALSA SoC dummy codec driver that bridges Greybus audio modules and APBridgeA transport/control.
- Important symbols: global `gbcodec`, stream-state helpers `gbaudio_module_enable_tx/rx()`, ALSA DAI ops `gbcodec_startup/hw_params/prepare/mute_stream/shutdown`, module registration `gbaudio_register_module()/gbaudio_unregister_module()`.
- Dependencies/integration: sits between ALSA SoC, topology/parser code, `audio_gb.c` protocol helpers, and `audio_apbridgea.c` transport helpers. Modules discovered by `audio_module.c` register themselves into the codec’s `module_list`.
- Risks: singleton `gbcodec` means the design assumes one codec instance. PCM support is hardcoded to stereo, 48 kHz, `S16_LE`, and the only built-in DAI is `apb-i2s0`. `find_data()` keys by `id`, but current module probing assigns `id = 0` to all data connections, so multi-data-cport setups look under-modeled.
- Study notes: DAPM widget events from `audio_topology.c` trigger `gbaudio_module_update()`, which steps the module-side stream state machine independently from the ALSA DAI state stored in `gbaudio_codec_dai::params`.
