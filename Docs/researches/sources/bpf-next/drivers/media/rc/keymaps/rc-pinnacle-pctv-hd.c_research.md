# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-pctv-hd.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-pctv-hd.c`
Purpose: RC5 keymap for the Pinnacle PCTV HD 800i mini remote, exported as `RC_MAP_PINNACLE_PCTV_HD`. It maps a small “mini remote” layout with transport controls, volume/channel, digits, and a few labeled-symbol buttons (`KEY_ZOOM`, `KEY_SUBTITLE`, `KEY_HELP`). Integration role is especially relevant because other drivers can choose this map name for bundled remotes. Risk: button semantics are partly comment-driven (“Square”, “T”, “?”), so behavior is conservative but not deeply standardized.
