# Research: sources/bpf-next/drivers/media/rc/xbox_remote.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/xbox_remote.c`
- Purpose: USB scancode receiver for the Xbox DVD Movie Playback Kit IR dongle.
- Important symbols: vendor IDs, 6-byte packet format comment in `xbox_remote_input_report()`, `struct xbox_remote`, and open/close callbacks that submit/kill one interrupt URB.
- Receive path: interrupt URB callback validates a fixed 6-byte payload and reports `data[2..3]` as a little-endian `RC_PROTO_XBOX_DVD` scancode via `rc_keydown()`.
- Integration role: probe validates a single interrupt IN endpoint, allocates `RC_DRIVER_SCANCODE`, builds product/path strings, assigns default keymap `RC_MAP_XBOX_DVD`, initializes the URB, and registers the rc device. The device only starts receiving when the rc device is opened.
- Dependencies: USB interrupt URBs and `rc-core` scancode mode.
- Risks: the driver ignores the reported `last_press_ms` fields beyond comments; malformed packets are logged and dropped; there is no explicit repeat or keyup logic beyond what rc-core timeout handling provides.
- Study notes: this is a minimal scancode-mode driver, useful as a contrast with the raw-mode USB receivers in the same directory.
