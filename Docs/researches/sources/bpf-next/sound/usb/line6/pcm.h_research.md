# Research: sources/bpf-next/sound/usb/line6/pcm.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/pcm.h`
- Purpose: shared PCM type/constant definitions and exported helpers for Line 6 devices.
- Important symbols/configuration: transport sizing constants (`LINE6_ISO_PACKETS`, `LINE6_ISO_INTERVAL`), stream-type enums, `line6_pcm_properties`, `line6_pcm_stream`, and `snd_line6_pcm`.
- Dependencies/integration: consumed by capture/playback/device-specific Line 6 code and generic driver core.
- Risks/study notes: comments explain the multi-consumer stream-sharing model; understanding `opened` vs `running` bitsets is key before tracing any Line 6 PCM bug.
