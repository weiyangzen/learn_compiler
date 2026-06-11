# Research: sources/bpf-next/sound/usb/pcm.c

Source group: `group-004409-0edafe7e88b1`
Grouped report: `Docs/researches/groups/group-004409-0edafe7e88b1_research.md`

## `sources/bpf-next/sound/usb/pcm.c`
- Purpose: core USB-audio PCM runtime implementation: format selection, sync-endpoint setup, hw constraints, PM/state transitions, and URB preparation/retirement for playback and capture.
- Key pieces: format search (`find_format`, exported wrappers), sync/pitch setup (`snd_usb_audioformat_set_sync_ep`, `snd_usb_init_pitch`), hw-param/open/close/prepare/free paths, dynamic ALSA hw rules (`hw_rule_*`, `setup_hw_info`), URB data movement (`retire_capture_urb`, `prepare_playback_urb`, DSD/DOP helpers), and trigger callbacks wired into `snd_usb_playback_ops` / `snd_usb_capture_ops`.
- Dependencies/integration: central coordinator between ALSA PCM, USB endpoint management (`endpoint.h`), UAC clocks, power domains (`power.h`), media graph helpers, and implicit-feedback handling. `snd_usb_set_pcm_ops()` is the public entry point for attaching these ops to a PCM device.
- Risks/study notes: this file is concurrency-sensitive and lock-heavy (`chip->mutex`, substream spinlock, PM locks, endpoint callbacks). Format selection is not just “first match”: it prefers compatible sync types and larger packet sizes. Low-latency playback, implicit feedback, and DSD handling are the most stateful paths to study first.
