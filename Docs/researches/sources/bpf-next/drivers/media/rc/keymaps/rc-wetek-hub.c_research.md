# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-wetek-hub.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-wetek-hub.c`
Purpose: NEC keymap for the WeTek Hub STB remote, exported as `RC_MAP_WETEK_HUB`. The map is intentionally small: power, home, mute/mouse, navigation, back/menu, and volume controls. Integration is tailored to WeTek Hub boards. Risk: no numeric or transport coverage means this map assumes a UI-driven appliance rather than a full TV remote workflow.
