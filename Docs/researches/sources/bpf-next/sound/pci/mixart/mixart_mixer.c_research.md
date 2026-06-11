# Research: sources/bpf-next/sound/pci/mixart/mixart_mixer.c

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/mixart/mixart_mixer.c`
- Purpose: ALSA mixer/control implementation for miXart analog, digital, and monitoring paths.
- Important symbols/configuration: large lookup tables `mixart_analog_level[]` and `mixart_digital_level[]`; update helpers `mixart_update_analog_audio_level()`, `mixart_update_playback_stream_level()`, `mixart_update_capture_stream_level()`, `mixart_update_monitoring()`; control factory `snd_mixart_create_mixer()`.
- Dependencies: mailbox protocol/message APIs, mixer state fields from `struct snd_mixart`, ALSA control/TLV APIs.
- Integration role: translates ALSA kcontrol operations into firmware level-setting messages against physical I/O, stream outputs, capture connectors, and monitoring mixer paths.
- Mixer model: analog master controls use physical-I/O level commands; per-stream digital controls use stream-level messages; monitoring controls manipulate connector output-monitor settings and may allocate/release monitoring-only pipes.
- Concurrency: all get/put paths serialize on `mgr->mixer_mutex`, separate from PCM setup and mailbox locks.
- Risks: `mixart_monitor_vol_put()` stores monitoring volume as boolean (`!!`) instead of preserving the requested 0..255 range, which looks suspicious from the visible code; monitoring pipe allocation/release is interwoven with control toggles and can affect resource lifetime unexpectedly.
- Study notes: if behavior looks wrong in userspace mixer controls, inspect the static dB tables and the mapping between ALSA control values and firmware float-bit constants.
