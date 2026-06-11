# Research: sources/bpf-next/sound/usb/hiface/pcm.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/hiface/pcm.c`
- Purpose: playback-only PCM engine for hiFace USB-SPDIF devices, using bulk URBs and device-specific sample-rate control messages.
- Important symbols/configuration: fixed transport sizing (`PCM_N_URBS`, `PCM_PACKET_SIZE`, `PCM_BUFFER_SIZE`); `pcm_runtime` tracks playback stream state, panic flag, URBs, and wait queues; `hiface_pcm_set_rate()` translates ALSA rates to vendor request values; `hiface_pcm_out_urb_handler()` refills and resubmits URBs; ALSA ops are implemented by `hiface_pcm_open/close/prepare/trigger/pointer`.
- Dependencies/integration: coupled to hiFace `chip.c`; uses `usb_control_msg_send()` for rate selection and `usb_fill_bulk_urb()` for streaming, not the generic USB-audio endpoint layer.
- Risks/study notes: only `SNDRV_PCM_FORMAT_S32_LE` stereo is exposed; “panic” is a coarse fatal state after URB failure; period accounting compares byte counters against `runtime->period_size`, which is ALSA frames, so this path deserves careful unit review when debugging timing.
