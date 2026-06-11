# Research: sources/bpf-next/drivers/hid/hid-prodikeys.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-prodikeys.c`
- Purpose: hybrid HID + ALSA rawmidi driver for the Creative Prodikeys PC-MIDI keyboard, also exposing extra multimedia keys and sysfs controls for MIDI behavior.
- Important symbols/config: `struct pcmidi_snd` ties HID state to ALSA objects, sustain timers, MIDI channel/octave/sustain settings, and extra-key input state. Sysfs attrs `channel`, `sustain`, and `octave` are writable. HID reports `0x01`, `0x03`, `0x04`, and output report `0x06` form the device-specific protocol; `pk_report_fixup()` patches a bad report count in the descriptor.
- Dependencies/integration: USB-only probe allocates `pcmidi_snd`, parses HID, starts transport, initializes ALSA card/rawmidi input, sets up interface-1-only extra keys, and uses timers to delay note-off events for sustain emulation. `PK_QUIRK_NOGET` can reapply `HID_QUIRK_NOGET` after `hid_parse()`.
- Risks/study notes: interface-number checks are pervasive; only interface 1 gets MIDI and extra-key setup. Sustain uses a fixed pool of 32 timers, so more simultaneous sustained note-offs will silently stop at pool exhaustion. Several sysfs show/store helpers use `sprintf`/`strlen(buf)` style older APIs rather than bounded emit helpers.
