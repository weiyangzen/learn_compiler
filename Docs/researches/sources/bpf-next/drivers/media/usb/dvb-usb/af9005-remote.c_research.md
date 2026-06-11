# Research: sources/bpf-next/drivers/media/usb/dvb-usb/af9005-remote.c

Source group: `group-002249-e0c7e05a2c9f`
Grouped report: `Docs/researches/groups/group-002249-e0c7e05a2c9f_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005-remote.c`
Purpose: Standalone AF9005 remote-control decoder module exporting a keymap and raw pulse decoder used by the main AF9005 USB driver.

Important symbols/configuration:
- `rc_map_af9005_table[]`: two sets of custom/data pairs mapped to Linux keycodes, likely for two remote variants.
- `repeatable_keys[]`: only volume/channel keys generate repeats.
- `af9005_rc_decode()`: interprets raw timing data. It detects repeat frames by comparing `space * 3 < mark`, otherwise parses 32 bits from 4-byte mark/space chunks, validates `0xfe` prefix and `dat == ~invdat`, and translates through the exported table.
- Module debug knob: `dvb_usb_af9005_remote_debug`.

Dependencies:
- `af9005.h` for `dvb_usb_device`, logging helpers, and shared types.
- Linux IR keycodes and `rc_map_table` helpers like `rc5_custom()` / `rc5_data()`.

Integration role:
- `af9005.c` dynamically requests `af9005_rc_decode`, `rc_map_af9005_table`, and `rc_map_af9005_table_size` via `symbol_request()` during module init. If unavailable, remote support is disabled.

Risks:
- Decoder is tightly coupled to one raw timing format and ignores all unknown or malformed frames silently.
- Repeat support is intentionally limited; other keys never auto-repeat.
- Exported globals are mutable, not `const`.

Study notes:
- This is not using modern rc-core decoding infrastructure; it is a legacy decoder shim.
- The main driver only polls raw remote bytes and delegates all protocol interpretation here.
