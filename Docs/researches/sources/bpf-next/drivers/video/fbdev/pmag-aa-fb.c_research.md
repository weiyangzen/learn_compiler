# Research: sources/bpf-next/drivers/video/fbdev/pmag-aa-fb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/pmag-aa-fb.c`
- Purpose: TurboChannel PMAG-AA framebuffer driver for a fixed 1280x1024 monochrome-style display with Bt455 colormap and Bt431 hardware cursor support.
- Important symbols/configuration: fixed mode structs `aafb_defined` and `aafb_fix`; private state `struct aafb_par`; fb ops `aafb_blank()` and `aafb_cursor()`.
- Dependencies: TurboChannel bus, `bt455.h`, `bt431.h`, fbdev fixed-I/O helpers.
- Integration role: very small fixed-function driver that maps the card, initializes cursor/color hardware, and registers a framebuffer with no runtime mode-setting logic.
- Risks: the visual/model is unusual (`FB_VISUAL_MONO10` with 8-bit storage and mostly grayscale semantics); there is no `setcolreg()` path, so palette control is intentionally minimal; mapping arithmetic for `bt455`/`bt431` depends on the fixed card layout.
- Study notes: blanking is implemented by writing a single Bt455 colormap entry; cursor colors are encoded through overlay/cmap slots rather than a general palette API.
