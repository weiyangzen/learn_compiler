# Research: sources/bpf-next/sound/usb/format.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/format.h`
- Purpose: format-parser API for UAC1/2 and UAC3 descriptors.
- Important symbols/configuration: exports `snd_usb_parse_audio_format()` and `snd_usb_parse_audio_format_v3()`.
- Dependencies/integration: used by descriptor-scanning/probe logic to populate `audioformat` entries.
- Risks/study notes: callers must provide already-located class-specific descriptors and a writable `audioformat`.
