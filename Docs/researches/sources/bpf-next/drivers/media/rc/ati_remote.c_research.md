# Research: sources/bpf-next/drivers/media/rc/ati_remote.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/ati_remote.c`
- Purpose: USB RF remote driver for ATI/X10-family receivers, combining rc-core scancode handling with optional mouse emulation.
- Important symbols: module params (`channel_mask`, `repeat_filter`, `repeat_delay`, `mouse`), `ati_remote_tbl[]`, shared open/close refcounting, URB init/send logic, and input report path.
- Dependencies: USB interrupt URBs, rc-core, input subsystem, model-specific keymap selection from USB descriptors.
- Integration role: registers an `rc_dev` for non-mouse buttons and optionally a separate `input_dev` for pointer/mouse-button behavior from the same hardware stream.
- Risks: repeat suppression is custom and intentionally bypasses rc-core repeat logic; protocol parsing relies on checksum/channel packing assumptions; dual-user open refcount (`rc` plus `input`) must stay balanced.
- Study notes: scancodes `>= 0x70` are dynamically interpreted as either scrollwheel or mouse depending on keymap content, which is a notable behavior pivot.
