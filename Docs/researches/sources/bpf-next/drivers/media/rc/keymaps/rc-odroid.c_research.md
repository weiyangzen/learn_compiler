# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-odroid.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-odroid.c`
Purpose: compact NEC keymap for the HardKernel ODROID remote, registered as `RC_MAP_ODROID`. The table is small and oriented around Android/STB navigation: power, home, menu, back, mute, arrows, volume. Integration is straightforward and intended for boards using this bundled remote. Risk/study note: no numeric/media keys are provided, so this map is tightly scoped to UI navigation use cases.
