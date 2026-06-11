# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-tanix-tx3mini.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tanix-tx3mini.c`
Purpose: NEC keymap for the Tanix TX3 mini STB remote, exported as `RC_MAP_TANIX_TX3MINI`. The map is Android/STB centric: color keys, navigation, home/back/menu, volume, prev/next, digits, subtitle, and delete. Integration is for Amlogic-style TV boxes using rc-core. Risk: some keys are repurposed as comments note (“mouse”, “1/a”), so UI-specific layers likely matter more than raw keycodes.
