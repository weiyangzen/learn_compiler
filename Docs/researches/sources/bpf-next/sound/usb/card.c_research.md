# Research: sources/bpf-next/sound/usb/card.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/card.c`
- Purpose: core ALSA `snd-usb-audio` driver entrypoint, handling card creation, interface aggregation, stream/mixer/MIDI discovery, power management, quirk application, and registration.
- Important symbols: many module params (`index`, `id`, `enable`, `vid`, `pid`, `device_setup`, `ignore_ctl_error`, `autoclock`, `lowlatency`, `quirk_alias`, `delayed_register`, `implicit_fb`, `quirk_flags`, `use_vmalloc`, `skip_validation`); platform hook APIs `snd_usb_register_platform_ops()`, `snd_usb_unregister_platform_ops()`, `snd_usb_rediscover_devices()`; core probe path `usb_audio_probe()`; helpers `snd_usb_audio_create()`, `snd_usb_create_streams()`, `snd_usb_create_stream()`, `try_to_register_card()`; lifecycle/power functions `usb_audio_disconnect()`, `snd_usb_lock_shutdown()`, `snd_usb_autoresume()`, suspend/resume handlers.
- Dependencies/config: integrates many local generic USB audio modules (`mixer`, `endpoint`, `stream`, `quirks`, `midi`, `midi2`, `media`, etc.) plus USB core and ALSA.
- Integration role: generic USB audio stack used for UAC devices; distinct from specialized subdrivers like 6Fire, BCD2000, and caiaq in this subset.
- Risks: complex multi-interface aggregation depends on `register_mutex`, `active`, `usage_count`, and `shutdown` atomics staying consistent; delayed/quirk-based registration paths are subtle; platform callbacks are singleton global state.
- Study notes: this file is the best entry for generic driver architecture: interface matching, quirk aliasing, stream discovery from UAC descriptors, and runtime PM/shutdown coordination all converge here.
