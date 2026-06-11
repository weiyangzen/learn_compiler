# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pine64.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pine64.c`
Purpose: NECX keymap for the Pine64 IR remote, exported as `RC_MAP_PINE64`. Important details are Android/STB-oriented mappings (`KEY_WWW`, `KEY_HOME`, `KEY_BACK`, `KEY_EPG` for “mouse”) and use of 24-bit NECX-style scancodes. Integration is for Pine64-based receivers using rc-core decode. Risk: comments show some keys are repurposed (“mouse”), so semantic meaning is partly UI-specific rather than protocol-specific.
