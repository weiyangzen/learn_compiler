# Research: sources/bpf-next/sound/usb/midi.h

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/midi.h`
- **Purpose:** Public API and endpoint-description types for the USB MIDI 1.0 implementation.
- **Important symbols/configuration:** `MIDI_MAX_ENDPOINTS` is fixed at `2`. `struct snd_usb_midi_endpoint_info` carries endpoint numbers, interrupt intervals, cable bitmasks, and associated jack IDs. The comments document which `quirk->data` layout is expected for each MIDI quirk type.
- **Dependencies:** Consumed by generic USB-audio code and device-specific drivers that call `snd_usbmidi_create()` or `__snd_usbmidi_create()`.
- **Integration role:** Defines the contract between quirk tables / special drivers and the generic MIDI constructor.
- **Risks:** The fixed two-endpoint model is a hard design limit in this layer; more complex interfaces must be represented within that constraint or by higher-level quirks.
- **Study notes:** The header comments are important: they encode the meaning of `quirk->data` for each supported quirk family.
