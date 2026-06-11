# Research: sources/bpf-next/sound/usb/midi.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/midi.c`
- **Purpose:** Main ALSA USB MIDI 1.0 implementation. It discovers MIDI endpoints, manages rawmidi devices/substreams, schedules input/output URBs, and adapts many vendor-specific packet protocols.
- **Important symbols/configuration:** `struct snd_usb_midi` is the top-level instance. `usb_protocol_ops` abstracts protocol-specific packetization. `snd_usbmidi_in_endpoint_create()` / `snd_usbmidi_out_endpoint_create()` allocate coherent buffers and URBs. `__snd_usbmidi_create()` is the central constructor and quirk switch. The file defines many protocol handlers: standard, Midiman, broken M-Audio running-status, CH345 broken sysex, CME, Akai, Novation, raw, FTDI, Tascam 122L, and Emagic.
- **Dependencies:** ALSA rawmidi/sequencer/control APIs, USB core, USB MIDI/class descriptors, power/helper/usbaudio local infrastructure, and device-specific quirk data from `snd_usb_audio_quirk`.
- **Integration role:** Used by the generic USB-audio driver and some device-specific drivers (for example UA-101) to attach MIDI streaming support to a USB interface. It also manages suspend/resume/disconnect for MIDI URBs.
- **Risks:** Descriptor parsing and endpoint detection are highly quirk-driven; malformed or nonstandard descriptors often cause early failure or protocol-specific fallback. Alternate-setting switching for Roland devices modifies interface state dynamically and couples to a mixer control (`"MIDI Input Mode"`). Error recovery relies on a timer-based resubmit loop after transient USB faults, which is robust but stateful and easy to misread.
- **Study notes:** The core control flow is: detect endpoints -> create rawmidi device -> create endpoint/port objects -> start input on demand. For understanding behavior, focus on `usb_protocol_ops`, `snd_usbmidi_do_output()`, `snd_usbmidi_in_urb_complete()`, and the quirk switch in `__snd_usbmidi_create()`. The large `snd_usbmidi_port_info[]` table is naming/seq-metadata only, not transport logic.
