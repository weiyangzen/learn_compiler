# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-twinhan1027.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-twinhan1027.c`
Purpose: NEC keymap for the Twinhan VP1027 DVB-S remote, exported as `RC_MAP_TWINHAN_VP1027_DVBS`. The table is broad and PC-like, including list/media/screen/sleep/video/equal/minus, language/audio/subtitle, colored keys, and standard navigation/transport/digits. Integration is typical rc-core registration. Risk: many keys are application-centric rather than pure TV semantics, so portability across frontend stacks is limited.
