# Research: sources/bpf-next/sound/usb/midi2.h

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/midi2.h`
- **Purpose:** Public API for MIDI 2.0 support, with compile-time fallback stubs.
- **Important symbols/configuration:** When `CONFIG_SND_USB_AUDIO_MIDI_V2` is enabled, it exports create/suspend/resume/disconnect/free helpers; otherwise `snd_usb_midi_v2_create()` falls back directly to `__snd_usbmidi_create()` and the lifecycle helpers become empty inlines.
- **Dependencies:** `midi.h` for the MIDI 1.0 fallback constructor and shared types.
- **Integration role:** Lets callers prefer the MIDI 2.0 path uniformly and defer the actual choice to build config and runtime probing.
- **Risks:** Feature availability is split across Kconfig, module params in `midi2.c`, and interface-descriptor probing; callers only see a single API.
- **Study notes:** The header encodes the policy that MIDI 2.0 support is optional and non-breaking for existing MIDI 1.0 callers.
