# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-total-media-in-hand-02.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-total-media-in-hand-02.c`
Purpose: RC5 keymap for the “Total Media In Hand_02” remote, under `RC_MAP_TOTAL_MEDIA_IN_HAND_02`. The table is media-center oriented with digits, stop/play/pause/record, arrows, zoom, snapshot, shuffle, channel/volume, and separate application power vs system power semantics. Integration is standard rc-core registration. Risk: there are two similarly named maps in this set, so device binding must distinguish the RC5 variant from the NECX variant.
