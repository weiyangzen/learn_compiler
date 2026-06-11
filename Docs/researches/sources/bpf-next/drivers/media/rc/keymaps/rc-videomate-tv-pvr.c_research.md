# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-tv-pvr.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-tv-pvr.c`
Purpose: legacy keymap for the Videomate TV PVR remote, exported as `RC_MAP_VIDEOMATE_TV_PVR`. The layout covers TV/DVD/radio source selection, transport controls, navigation, menu/setup/channel surf, digits, language, and sleep. Integration is purely via rc-core map lookup. Risk: compared with the S350 map this one is sparser and semantically shifted, so choosing the right map for a board family matters.
