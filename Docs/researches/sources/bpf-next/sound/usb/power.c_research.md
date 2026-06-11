# Research: sources/bpf-next/sound/usb/power.c

Source group: `group-004409-0edafe7e88b1`
Grouped report: `Docs/researches/groups/group-004409-0edafe7e88b1_research.md`

## `sources/bpf-next/sound/usb/power.c`
- Purpose: UAC3 power-domain discovery and state-switch logic.
- Key pieces: `snd_usb_find_power_domain()` scans class-specific interface descriptors for `UAC3_POWER_DOMAIN` records and matches entity IDs; `snd_usb_power_domain_set()` reads current state, writes a new one, and waits recovery times for D1/D2 to D0 transitions.
- Dependencies/integration: called by PCM suspend/resume and stream state transitions in `pcm.c`; relies on UAC2/UAC3 control requests over the device control pipe plus helper routines for descriptor validation and interface-number extraction.
- Risks/study notes: recovery delays are derived from descriptor fields and multiplied by 50 microseconds. Transition-to-D0 handling only expects prior states D1 or D2; anything else becomes `-EINVAL`.
