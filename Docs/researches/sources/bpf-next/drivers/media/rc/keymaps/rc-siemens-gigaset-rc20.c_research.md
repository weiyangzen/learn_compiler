# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-siemens-gigaset-rc20.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-siemens-gigaset-rc20.c`
Purpose: RC5 keymap for the Siemens Gigaset RC20 remote, exported as `RC_MAP_SIEMENS_GIGASET_RC20`. It is a modern, compact table with standard navigation/color/EPG/channel-volume controls and a few specific functions like `KEY_SHUFFLE` and `KEY_FAVORITES`. Integration is conventional but notable because the copyright year is recent relative to many legacy maps. Risk: `KEY_SHUFFLE` for the “double-arrow” button is semantically approximate and may represent product-specific behavior rather than literal shuffle.
