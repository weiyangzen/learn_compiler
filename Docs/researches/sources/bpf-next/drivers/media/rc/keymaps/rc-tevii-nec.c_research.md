# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-tevii-nec.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tevii-nec.c`
Purpose: legacy keymap for a TeVii remote, registered as `RC_MAP_TEVII_NEC` but using `RC_PROTO_UNKNOWN`. The table is large and STB-heavy: menu/last/open/record/PVR/time/favorites/EPG/info/audio/subtitle/list and many `KEY_F1`..`KEY_F6`/mode/video-mode actions. Integration depends on the attached driver’s raw decode path. Risk: despite “nec” in the filename, this map does not declare NEC protocol, so protocol assumptions should come from the receiver driver, not the map name.
