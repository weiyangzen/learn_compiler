# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-new.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-new.c`
Purpose: legacy keymap for a newer Pixelview remote used on PV MPEG 8000GT boards, under `RC_MAP_PIXELVIEW_NEW`. The table is similar to other Pixelview layouts but uses shorter scancodes and `RC_PROTO_UNKNOWN`, with time-shift, search, camera, and transport controls. Integration is for older drivers/boards that decode raw legacy frames. Risk: because protocol is unspecified here, correctness depends on receiver-side decoder setup outside this file.
