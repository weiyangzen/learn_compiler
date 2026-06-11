# Research: sources/bpf-next/sound/usb/usx2y/us144mkii_pcm.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii_pcm.c`
- Purpose: shared PCM core for the new TASCAM driver: hardware caps, routing helpers, rate programming, trigger/start-stop orchestration, and PCM device init.
- Important symbols/configuration: `tascam_pcm_hw`, feedback-pattern generator `fpo_init_pattern()`, routing helpers, `us144mkii_configure_device_for_rate()`, `tascam_pcm_hw_params()`, `tascam_pcm_trigger()`, `tascam_init_pcm()`.
- Dependencies/integration: rate setup sends a fixed sequence of class/vendor control messages using register constants from [`us144mkii.h`](sources/bpf-next/sound/usb/usx2y/us144mkii.h); trigger submits feedback, playback, and capture URBs that are completed in sibling files.
- Risks/study notes: stream trigger is effectively full-duplex global state, because starting playback also marks capture active; in the start loops, failed `usb_submit_urb()` paths call `atomic_dec(&active_urbs)` before the matching increment, which can underflow the counter; rate config is hardcoded to 44.1/48/88.2/96 kHz sequences only.
