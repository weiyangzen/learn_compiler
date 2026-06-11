# Research: sources/bpf-next/sound/usb/stream.c

Source group: `group-004410-5d41ea101bd5`
Grouped report: `Docs/researches/groups/group-004410-5d41ea101bd5_research.md`

## `sources/bpf-next/sound/usb/stream.c`
Purpose: parses USB audio streaming interfaces into ALSA PCM stream objects and `audioformat` records, wires endpoints, creates channel-map controls, and supports UAC1/UAC2/UAC3/BADD variants.

Important symbols/configuration: lifecycle helpers `audioformat_free()`, `free_substream()`, `snd_usb_audio_stream_free()`, `snd_usb_audio_pcm_free()`, and `snd_usb_init_substream()` manage ownership. `snd_usb_add_audio_stream()` merges formats by endpoint or allocates new `snd_usb_stream`/PCM devices. Channel-map support comes from `convert_chmap()`, `convert_chmap_v3()`, `add_chmap()`, and the `usb_chmap_ctl_*` callbacks. Parsing is split across `parse_uac_endpoint_attributes()`, terminal lookup helpers, `audio_format_alloc_init()`, `snd_usb_get_audioformat_uac12()`, `snd_usb_get_audioformat_uac3()`, `__snd_usb_parse_audio_interface()`, and `snd_usb_parse_audio_interface()`.

Dependencies/integration: depends on `quirks.h` for altsetting filtering and per-format attribute tweaks, on format/clock/helper code for descriptor parsing and sample-rate setup, on endpoint code for endpoint registration, and on power/media support for UAC3 power domains and media graph cleanup.

Risks/study notes: descriptor parsing is defensive but still complex; malformed lengths or wrong protocol tagging can silently skip interfaces. The code intentionally parses PCM first and then non-PCM formats, which matters for mixed-format devices. Probe-time `usb_set_interface()` side effects are conditioned by quirk flags like `SKIP_IFACE_SETUP` and `SET_IFACE_FIRST`, so studying failures requires tracking both descriptor parsing and later interface reconfiguration. The UAC3 path is more stateful because it issues control requests to fetch cluster descriptors and may allocate power-domain metadata.
