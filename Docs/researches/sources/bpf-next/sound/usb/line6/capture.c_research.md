# Research: sources/bpf-next/sound/usb/line6/capture.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/capture.c`
- Purpose: Line 6 PCM capture-side URB management, ALSA capture ops, buffer copying, and period notification.
- Important symbols/configuration: `submit_audio_in_urb()` and `line6_submit_audio_in_all_urbs()` manage iso IN URBs; `line6_capture_copy()` writes frames into the ALSA ring; `audio_in_callback()` handles received packets, stores “previous frame” state, and resubmits unless shutting down; `snd_line6_capture_ops` hooks into shared PCM helpers.
- Dependencies/integration: uses shared `snd_line6_pcm` state from `pcm.h`, generic Line 6 transport from `driver.h`, and common hw_params/prepare/trigger/pointer helpers in `line6/pcm.c`.
- Risks/study notes: callback contains explicit assumptions `LINE6_ISO_PACKETS == 1`; lock is dropped/reacquired around `snd_pcm_period_elapsed()`, so state invariants across that transition matter.
