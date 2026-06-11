# Research: sources/bpf-next/drivers/hid/hid-appleir.c

Source group: `group-001856-6145804197f6`
Grouped report: `Docs/researches/groups/group-001856-6145804197f6_research.md`

## `sources/bpf-next/drivers/hid/hid-appleir.c`
HID driver for Apple IR remotes. It discards generic HID mapping, decodes raw 5-byte packets, translates them into Linux input keys, and synthesizes key-release events via a timer because the hardware does not emit explicit key-up packets.

Important symbols/configuration:
- `KEY_MASK` and `TWO_PACKETS_MASK` support decoding button indices from the final packet byte.
- `appleir_key_table[]` maps decoded indices to Linux keycodes such as `KEY_MENU`, `KEY_PLAYPAUSE`, `KEY_FORWARD`, `KEY_BACK`, and volume keys.
- `struct appleir` tracks the input device, per-index keymap, current pressed key, previous half of a two-packet command, and a timer/spinlock pair.
- `get_key()` extracts the logical key and uses a negative return value to signal the first half of a two-packet command.
- `appleir_raw_event()` recognizes:
  - normal keydown packets (`0x25 0x87 0xee ...`)
  - repeat packets (`0x26 ...`)
  - possible flat-battery packets (`0x25 0x87 0xe0 ...`)
- `key_up_tick()` releases the current key after `HZ / 8`.

Dependencies/integration:
- Uses HID raw-event interception plus standard input core reporting.
- `.input_mapping` returns `-1`, so the generic HID parser does not create mappings; `.input_configured` builds the input keymap directly.
- Probe forces input setup with `HID_QUIRK_HIDINPUT_FORCE` and also enables hiddev exposure via `HID_CONNECT_HIDDEV_FORCE`.

Risks/study notes:
- Protocol decoding is packet-signature-based and assumes fixed 5-byte reports.
- Repeat handling re-emits key-down and refreshes the synthetic key-up timer; missed packets could leave perceived key state timing-sensitive.
- Flat-battery detection is only a log message and does not change device behavior.
