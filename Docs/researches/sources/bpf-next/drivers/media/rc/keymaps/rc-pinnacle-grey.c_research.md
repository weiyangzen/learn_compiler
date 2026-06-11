# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-grey.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-grey.c`
Purpose: legacy keymap for a Pinnacle “grey” remote, registered as `RC_MAP_PINNACLE_GREY`. Notable symbols include letter keys (`KEY_P`, `KEY_L`, `KEY_I`) and media/tuner controls, implying the hardware has branded nonstandard buttons. Dependencies are the standard keymap interfaces only. Risk: these letter-key mappings are intentionally literal, so application behavior depends on userspace binding them meaningfully.
