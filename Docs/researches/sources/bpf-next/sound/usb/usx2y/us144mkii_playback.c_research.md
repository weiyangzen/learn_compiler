# Research: sources/bpf-next/sound/usb/usx2y/us144mkii_playback.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii_playback.c`
- Purpose: playback-side PCM ops plus feedback-clock handling for synchronized playback/capture.
- Important symbols/configuration: `tascam_playback_ops`, `playback_urb_complete()`, `feedback_urb_complete()`, and `tascam_stop_pcm_work_handler()`; playback packet sizes are re-derived from the feedback accumulator pattern, and feedback URBs update both playback and capture progress counters.
- Dependencies/integration: depends on feedback pattern state seeded in `tascam_pcm_hw_params()` and prepared in `tascam_playback_prepare()`; uses routing helper from [`us144mkii_pcm.c`](sources/bpf-next/sound/usb/usx2y/us144mkii_pcm.c); drives ALSA `snd_pcm_period_elapsed()` and xrun stop work.
- Risks/study notes: this file is the driver’s timing center, so `feedback_accumulator_pattern`, `feedback_synced`, and `feedback_consecutive_errors` are the key fields to trace; capture period progress is inferred from feedback rather than actual capture URB byte counts; failure/unwind of resubmitted URBs is asymmetric and worth checking against `active_urbs` accounting.
