# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-purpletv.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-purpletv.c`
Purpose: legacy keymap for the PurpleTV remote, under `RC_MAP_PURPLETV`. Important details are TV-centric mappings for digits, recall, volume/channel, zoom, source, MTS/language, autoscan, timeshift, and transport keys. Integration role is passive lookup in rc-core. Risk: a few transport comments include question marks (“Forward ?”, “Backward ?”), signaling uncertain historical mapping.
