# Research: sources/bpf-next/sound/usb/midi2.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/midi2.c`
- **Purpose:** USB MIDI 2.0 / UMP transport support with automatic fallback to the MIDI 1.0 implementation when the interface, quirk, or module parameters do not allow MIDI 2.0 use.
- **Important symbols/configuration:** Module parameters `midi2_enable` and `midi2_ump_probe` gate feature activation and UMP 1.1 endpoint probing. `struct snd_usb_midi2_endpoint` tracks one USB EP plus URBs and runtime state. `struct snd_usb_midi2_ump` groups one or two USB EPs into a UMP endpoint. `snd_usb_midi_v2_create()` is the entry point; it switches to altsetting 1, parses MIDI 2.0 endpoints and group terminal blocks (GTBs), starts input URBs, optionally probes UMP endpoint info, creates GTB-based blocks, then optionally attaches legacy rawmidi shims.
- **Dependencies:** ALSA UMP core (`snd_ump_*`), USB MIDI 2.0 descriptors (`midi-v2.h`), USB-audio core structures, and fallback `__snd_usbmidi_create()` from the MIDI 1.0 layer.
- **Integration role:** This is the preferred MIDI path when `CONFIG_SND_USB_AUDIO_MIDI_V2` is enabled and the interface exposes a MIDI 2.0 alternate setting; otherwise it delegates back to the MIDI 1.0 constructor.
- **Risks:** The implementation assumes altsetting `1` is the MIDI 2.0 view. GTB parsing is descriptor-driven and tolerant of partial information, so block/protocol info may fall back to static defaults. Input URBs are started globally for the interface, while output URBs are allocated per-open; that split is intentional but makes lifecycle analysis less linear than MIDI 1.0.
- **Study notes:** Read it in layers: endpoint parsing (`parse_midi_2_0_endpoints()`), EP pairing to UMPs (`find_matching_ep_partner()` / `create_midi2_ump()`), GTB parsing (`parse_group_terminal_blocks()`), then runtime URB handling (`submit_io_urbs()`, input/output completions). The code translates USB packet endianness with `cpu_to_le32_array()` / `le32_to_cpu_array()` around UMP payloads.
