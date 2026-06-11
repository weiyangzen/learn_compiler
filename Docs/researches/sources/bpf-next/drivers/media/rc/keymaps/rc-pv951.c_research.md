# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pv951.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pv951.c`
Purpose: legacy keymap for the PV951 remote, registered as `RC_MAP_PV951`. It includes common TV controls plus a number of uncertain semantic matches noted in comments, such as duplicate `KEY_TV` assignments and unusual uses of `KEY_EQUAL`, `KEY_KPPLUS`, and `KEY_SOUND`. Integration is unchanged from other keymap-only modules. Risk: this map explicitly encodes uncertainty, so it should be treated as a best-effort compatibility table.
