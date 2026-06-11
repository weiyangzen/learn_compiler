# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-m1f.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-m1f.c`
Purpose: legacy keymap for the Compro Videomate K100/M1F remote, exposed as `RC_MAP_VIDEOMATE_K100`. It is one of the richer legacy maps, mixing tuner/video/radio/camera/search/navigation, transport keys, digits with star/hash, color keys, teletext, and app/window controls. Integration is standard map registration. Risk: multiple nonstandard keys (`KEY_NEW`, `KEY_CYCLEWINDOWS`, `KEY_ANGLE`, `KEY_SCREEN`) mean user-visible behavior is heavily frontend-dependent.
