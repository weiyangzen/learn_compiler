# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-technisat-usb2.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-technisat-usb2.c`
Purpose: RC5 keymap for the SkyStar HD USB / TechniSat USB2 remote, exported as `RC_MAP_TECHNISAT_USB2`. Important details are richer STB/media bindings like `KEY_VIDEO` for EXT, `KEY_REFRESH`, `KEY_LANGUAGE`, `KEY_PROGRAM`, and colored keys. Integration is conventional rc-core registration. Risk/study note: `MODULE_DESCRIPTION` still says “TechniSat TS35 remote controller keytable”, which looks like a copy/paste metadata mismatch rather than functional code.
