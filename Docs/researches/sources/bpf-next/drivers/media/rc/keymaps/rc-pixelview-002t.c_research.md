# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-002t.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-002t.c`
Purpose: NECX keymap for the Pixelview 002-T remote, registered as `RC_MAP_PIXELVIEW_002T`. It is a relatively small table centered on digits, channel/volume, directional controls, and record/snapshot/zoom. Integration is simple map registration. Risk/study note: this file uses `KEY_POWER2` rather than `KEY_POWER`, preserving remote intent but potentially differing from system power expectations.
