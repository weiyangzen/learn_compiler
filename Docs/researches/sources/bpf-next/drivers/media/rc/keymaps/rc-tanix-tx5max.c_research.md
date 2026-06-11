# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-tanix-tx5max.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tanix-tx5max.c`
Purpose: NECX keymap for the Tanix TX5 max STB remote, registered as `RC_MAP_TANIX_TX5MAX`. It is similar in shape to the Pine64/TX3-style Android remotes, using extended scancodes and focusing on navigation/home/menu/back, digits, volume, and subtitle/mouse. Integration is purely keymap-level. Risk: button semantics are intentionally sparse and product-specific, so this map is not a general TV remote abstraction.
