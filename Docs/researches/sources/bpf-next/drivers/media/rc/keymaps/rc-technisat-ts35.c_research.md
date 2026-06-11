# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-technisat-ts35.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-technisat-ts35.c`
Purpose: legacy keymap for the TechniSat TS35 remote, registered as `RC_MAP_TECHNISAT_TS35`. The table is compact and STB-oriented: digits, TV/media/power, navigation, EPG/back/menu/info, color keys, teletext, stop, and help. Integration is the standard register/unregister pattern, with anonymous `init_rc_map`/`exit_rc_map` names local to the TU. Risk: protocol remains `RC_PROTO_UNKNOWN`, so correctness depends on the bound receiver driver.
