# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-nebula.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-nebula.c`
Purpose: static keymap module for the Nebula remote, registering `RC_MAP_NEBULA` with `RC_PROTO_RC5`. Important symbols are the `nebula[]` scan table, `nebula_map`, and the `module_init/module_exit` registration hooks. Integration is minimal: rc-core consumes this map when a device selects the map name. Risk/study note: several vendor-specific buttons are mapped to generic `KEY_F13`..`KEY_F19`/keypad symbols, so userspace meaning depends on higher layers rather than kernel semantics.
