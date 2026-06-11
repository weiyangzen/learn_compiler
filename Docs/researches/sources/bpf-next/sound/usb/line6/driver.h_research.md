# Research: sources/bpf-next/sound/usb/line6/driver.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/driver.h`
- Purpose: shared constants, device capability model, and core `usb_line6` state structure for the Line 6 family.
- Important symbols/configuration: transport constants (`LINE6_TIMEOUT`, fallback packet sizes, MIDI framing constants), capability bits `LINE6_CAP_*`, `struct line6_properties`, and `struct usb_line6` containing card, URB, message FIFO, MIDI/PCM pointers, and callback hooks.
- Dependencies/integration: included across all Line 6 sources; defines the contract device-specific drivers must fill.
- Risks/study notes: `usb_line6` mixes transport, ALSA, and message-buffering state; concurrency analysis needs both workqueue and URB callback paths.
