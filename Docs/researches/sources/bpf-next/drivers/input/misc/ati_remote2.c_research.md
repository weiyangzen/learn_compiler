# Research: sources/bpf-next/drivers/input/misc/ati_remote2.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/ati_remote2.c`
- Purpose: USB driver for ATI/Philips Remote Wonder II RF remotes, including mouse-like motion and per-mode keymaps.
- Important symbols: module params `channel_mask`/`mode_mask`, dual-URB design (`urb[0]` mouse, `urb[1]` key), `ati_remote2_input_mouse()`, `ati_remote2_input_key()`, dynamic keymap getters/setters, and USB PM/reset handlers.
- Dependencies: USB input, autosuspend, sysfs attribute groups.
- Integration role: claims two USB interfaces, filters by remote channel and mode, exposes EV_REL + EV_KEY input, and supports remapping by mode-scancode.
- Risks: state is moderately intricate across URBs, PM, and reset paths; device defaults are copied from module-global masks; mode key `0x3f` needs special filtering to avoid mouse-pad false key events.
- Study notes: the scancode space is effectively `(mode << 8) | hw_code`, which drives the custom keymap API.
