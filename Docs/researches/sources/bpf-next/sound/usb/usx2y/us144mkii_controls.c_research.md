# Research: sources/bpf-next/sound/usb/usx2y/us144mkii_controls.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii_controls.c`
- Purpose: exposes ALSA mixer controls for playback/capture routing and a read-only sample-rate indicator.
- Important symbols/configuration: enumerated control text arrays, `tascam_line_out_*`, `tascam_digital_out_*`, `tascam_capture_12_*`, `tascam_capture_34_*`, `tascam_samplerate_get()`, and `tascam_create_controls()`.
- Dependencies/integration: routing controls only mutate `struct tascam_card` fields under `tascam->lock`; actual effect is applied later by `process_playback_routing_us144mkii()` / `process_capture_routing_us144mkii()`. Sample-rate reads use a USB Audio Class `GET_CUR` control request.
- Risks/study notes: these controls are software routing selectors, not visible hardware reconfiguration writes; `tascam_samplerate_get()` returns `0` on short/failed reads instead of surfacing an error after allocation succeeds, so user-visible state can look valid-but-zero.
