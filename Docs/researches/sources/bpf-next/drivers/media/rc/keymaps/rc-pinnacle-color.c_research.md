# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-color.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-color.c`
Purpose: legacy keymap for a Pinnacle “color” remote, using `RC_PROTO_UNKNOWN` and `RC_MAP_PINNACLE_COLOR`. The table covers colored teletext keys, navigation, transport controls, and digit entry, with a few PC-ish actions like `KEY_PRINT`. Integration is passive via rc-core map lookup. Risk: unknown protocol and old naming suggest this exists mainly for backward compatibility rather than modern normalized behavior.
