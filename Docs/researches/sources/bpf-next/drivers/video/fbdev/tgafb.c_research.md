# Research: sources/bpf-next/drivers/video/fbdev/tgafb.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/tgafb.c`
- Purpose: framebuffer driver for DEC 21030 TGA / SFB+, supporting both PCI and TurboChannel variants, with hardware mode setting, RAMDAC programming, and accelerated blit/fill/copy paths.
- Important symbols/config: `struct tga_par` comes from `video/tgafb.h`; default mode options differ by bus (`640x480@60` for PCI, `1280x1024@72` for TC); `tgafb_set_par()` computes timing registers, programs PLL via `tgafb_set_pll()`, and initializes BT485/BT459/BT463 RAMDACs depending on card type.
- Dependencies: integrates with both PCI and TC buses, uses TGA register macros from `video/tgafb.h`, and relies on bus-specific detection (`dev_is_pci`, `TGA_BUS_TC`).
- Integration role: `tgafb_register()` handles enable/map/probe, chooses a default mode database, allocates cmap, calls `tgafb_set_par()`, and registers one framebuffer instance; unregister reverses mapping and resource claims.
- Risks: busy-wait loops are common, pixel format support is intentionally narrow (8bpp or 32bpp only), and 32bpp copy acceleration is incomplete enough that generic fallback is used for many cases.
- Study notes: the accelerated image/fill/copy routines are worth reading because they document TGA’s odd write-driven command model; `tgafb_check_var()` also codifies key hardware constraints such as non-interlaced-only and line-width multiple-of-8 requirements.
