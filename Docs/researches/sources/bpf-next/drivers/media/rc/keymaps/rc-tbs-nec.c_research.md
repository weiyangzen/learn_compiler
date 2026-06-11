# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-tbs-nec.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tbs-nec.c`
Purpose: legacy keymap for a TBS NEC-labeled remote, exposed as `RC_MAP_TBS_NEC` but marked `RC_PROTO_UNKNOWN`. Notable entries include `KEY_10CHANNELSUP/DOWN`, favorites, subtitle, EPG, zoom, menu/exit, and standard channel/volume/navigation controls. Integration depends on some external legacy decoder path rather than the NEC protocol enum. Risk: the name suggests NEC but the map deliberately avoids declaring a concrete protocol, which is an important maintenance clue.
