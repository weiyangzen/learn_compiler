# Research: sources/bpf-next/sound/usb/6fire/control.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/control.h`
- Purpose: control runtime declarations and samplerate enums for the 6Fire driver.
- Important symbols: `CONTROL_RATE_*` enum ordering matches packet size/rate arrays in other files; `struct control_runtime` stores callbacks for streaming/rate/channel changes plus switch and gain state bitfields.
- Dependencies/config: includes `common.h`.
- Integration role: state bridge between ALSA controls and PCM/comm logic.
- Risks: `element[CONTROL_MAX_ELEMENTS]` exists but is unused in visible code.
- Study notes: `usb_streaming` and `digital_thru_switch` jointly influence hardware streaming state.
