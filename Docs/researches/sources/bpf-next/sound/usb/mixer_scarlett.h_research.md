# Research: sources/bpf-next/sound/usb/mixer_scarlett.h

Source group: `group-004407-2f0da547179c`
Grouped report: `Docs/researches/groups/group-004407-2f0da547179c_research.md`

## `sources/bpf-next/sound/usb/mixer_scarlett.h`
- Purpose: declaration header for the Scarlett/Forte mixer modules.
- Important symbols: `snd_scarlett_controls_create()` and `snd_forte_controls_create()`.
- Dependencies: external `struct usb_mixer_interface`.
- Integration role: lets `mixer_quirks.c` route older Focusrite device IDs into the appropriate implementation.
- Risks: small API surface; changes here directly affect quirk dispatch in the main mixer quirk file.
- Study notes: the separate entrypoints mirror the protocol split visible in `mixer_scarlett.c` between generic Scarlett devices and the Forte-specific control path.
