# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-wetek-play2.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-wetek-play2.c`
Purpose: NECX keymap for the WeTek Play 2 STB remote, registered as `RC_MAP_WETEK_PLAY2`. It is richer than the Hub map, including digits, sleep, home/back/config(mouse)/EPG/screen/menu rings, favorites, subtitle, paging, colored keys, transport controls, and record/play/stop. Integration is standard rc-map registration. Risk: several keycodes are chosen to preserve UI meanings (`KEY_CAPSLOCK`, `KEY_CONFIG`, `KEY_SCREEN`) and may require userspace interpretation.
