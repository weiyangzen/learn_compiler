# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-xbox-360.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-xbox-360.c`
Purpose: RC6-MCE keymap for the Xbox 360 Universal Media Remote, registered as `RC_MAP_XBOX_360`. Important symbols include DVD/menu/title/display mappings, media/navigation/color keys, channel/volume, record, clear, digits, and Xbox-specific buttons like `KEY_LEFTMETA`; unlike most tables, entries are written `{KEY_..., scancode}` rather than `{scancode, KEY_...}` in the visible code. Integration target is rc-core’s RC6-MCE decode path. Risk/study note: that apparent field-order inversion is the standout item to verify against `struct rc_map_table`; if this is not a macro trick elsewhere, it would be ABI-sensitive and worth close inspection.
