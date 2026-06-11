# Research: sources/bpf-next/sound/usb/line6/pcm.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/pcm.c`
- Purpose: shared PCM framework for Line 6 devices, covering stream acquire/release, trigger/prepare/hw_params/pointer helpers, buffer lifecycle, mixer controls, URB cleanup, and PCM object creation.
- Important symbols/configuration: state-sharing model via `LINE6_STREAM_*` and `LINE6_FLAG_*`; stream start/stop in `line6_stream_start()/stop()`; duplex resource management in `line6_pcm_acquire()/release()`; ALSA helpers `snd_line6_trigger()`, `snd_line6_hw_params()`, `snd_line6_hw_free()`, `snd_line6_prepare()`; mixer controls for playback volume and impulse response behavior.
- Dependencies/integration: coordinates capture/playback URB code, generic `usb_line6` transport, and device-specific PCM properties; device frontends call `line6_init_pcm()`.
- Risks/study notes: this layer multiplexes ALSA PCM, software monitoring, impulse response, and capture-helper modes onto one transport; stop paths depend on unlink-and-wait behavior rather than hard ownership isolation.
