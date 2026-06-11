# Research: sources/bpf-next/sound/usb/usx2y/usbusx2y.h

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usbusx2y.h`
- Purpose: core internal header for the legacy US-X2Y driver family.
- Important symbols/configuration: `nr_of_packs()` policy, async sequence structs, main device state `struct usx2ydev`, per-stream state `struct snd_usx2y_substream`, state constants `STATE_*`, and exported constructors/helpers.
- Dependencies/integration: ties together ALSA PCM, USB MIDI, hwdep PCM, shared-memory control definitions, and device-specific helper functions.
- Risks/study notes: this header encodes most cross-file state transitions; the `state` ladder and shared `usx2ydev->subs[]` array are the main model to understand before reading the old audio transport code.
