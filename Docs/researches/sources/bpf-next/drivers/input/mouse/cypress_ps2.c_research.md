# Research: sources/bpf-next/drivers/input/mouse/cypress_ps2.c

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/cypress_ps2.c`
Purpose: PS/2 Cypress trackpad driver implementing device detection, proprietary extension command transport, absolute-mode setup, packet parsing, multitouch slot assignment, and reconnect/reset handling.

- Important symbols/config:
  `cypress_send_ext_cmd()` encodes the proprietary 4-nibble command scheme via repeated PS/2 `SETRES` prefix writes plus `GETINFO`.
  `cypress_parse_packet()` decodes 1- or 2-contact absolute packets and button/tap bits into `struct cytp_report_data`.
  `cypress_validate_byte()` uses the first byte to validate format and dynamically adjust packet size.
- Dependencies:
  Uses `struct cytp_data` and command/bit macros from `cypress_ps2.h`.
  Depends on the generic `psmouse` and `libps2` layers plus Linux input MT helpers.
- Integration role:
  Entry points are `cypress_detect()` and `cypress_init()`, which wire this protocol into the PS/2 mouse stack by setting `protocol_handler`, `set_rate`, reconnect/disconnect hooks, and input capabilities.
  Reports multitouch through `input_mt_assign_slots()` with only `CYTP_MAX_MT_SLOTS == 2`.
- Behavior highlights:
  Detection is simple: proprietary ID command must return signature bytes `0x33 0xCC`.
  Firmware version/metrics queries derive geometry, max coordinates, and pressure ranges; defaults are used if metrics are unsupported.
  `cypress_set_absolute_mode()` switches to absolute-with-pressure reporting and sets packet size to 5 until first-byte validation adjusts it.
  `cypress_process_packet()` converts parsed contacts into MT slots, reports button states, and syncs the frame.
- Risks:
  Packet decoding is tightly coupled to firmware bit layout and only handles up to two tracked contacts even though header encoding may represent more.
  `cypress_get_finger_count()` treats some encodings as 4/5-finger or invalid palm-like states, but downstream reporting still only exposes two slots.
  Recovery paths for PS/2 extension commands are heuristic and retry-based; bad device state may still leave command sync broken.
- Study notes:
  This is a much older/simpler stack than the I2C Cyapa/Elan code: no firmware flashing sysfs, little runtime PM, and packet parsing is entirely first-byte-driven.
  Tap suppression of synthetic left-click zones is an explicit behavioral choice in `cypress_parse_packet()`.
