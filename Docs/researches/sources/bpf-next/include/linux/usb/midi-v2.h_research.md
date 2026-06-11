# Research: sources/bpf-next/include/linux/usb/midi-v2.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/midi-v2.h`
- Purpose: USB MIDI 2.0 descriptor definitions layered on top of existing MIDI 1.0 support.
- Important symbols: descriptor subtype/revision constants, `struct usb_ms20_endpoint_descriptor`, `DECLARE_USB_MS20_ENDPOINT_DESCRIPTOR(n)`, and group terminal block descriptor structs.
- Dependencies/integration: includes `<linux/usb/midi.h>`; used by gadget/host MIDI code that builds or parses MIDI 2.0 class-specific descriptors.
- Risks/study notes: several comments explicitly reuse MIDI 1.0 semantics; variable-length endpoint descriptors require careful size calculation with `USB_DT_MS20_ENDPOINT_SIZE(n)`.
