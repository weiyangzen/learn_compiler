# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-x96max.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-x96max.c`
Purpose: NEC keymap for the X96-max STB remote, exported as `RC_MAP_X96MAX`. The table mixes navigation/home/menu/playback with digit entry, mute/config, EPG/mouse, and volume controls; comments also note a separate TV-control block that is not mapped here. Integration is for Android-box style IR receivers. Risk: some hardware buttons appear intentionally unsupported or delegated to TV programming logic, so the visible keymap is only a subset of the physical remote.
