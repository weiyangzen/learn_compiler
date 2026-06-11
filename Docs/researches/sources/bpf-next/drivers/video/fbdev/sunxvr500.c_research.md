# Research: sources/bpf-next/drivers/video/fbdev/sunxvr500.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/sunxvr500.c`
- Purpose: PCI `fbdev` driver for Sun XVR-500 / Expert3D hardware, with explicit RAMDAC access and a workaround for duplicated 8bpp framebuffers.
- Important symbols/config: `struct e3d_info` adds RAMDAC mapping, framebuffer offset registers, `fb8_buf_diff`, and a spinlock; `RAMDAC_VID_*` constants describe layout registers; `e3d_clut_write()` writes 10-bit CLUT entries.
- Dependencies: depends on PCI BAR 1 for registers/RAMDAC and BAR 0 for framebuffer memory, with offsets derived from RAMDAC video layout registers; OF properties still provide width/height/depth.
- Integration role: `e3d_pci_register()` reads the card’s live RAMDAC layout, computes the active 8bpp buffer base, maps VRAM, installs fb metadata, and registers the framebuffer.
- Risks: the comment admits incomplete understanding of the dual-8bpp/WID scheme; `e3d_imageblit()`, `e3d_fillrect()`, and `e3d_copyarea()` mirror operations into both 8bpp buffers as a hack, which is safe for visibility but not architecturally clean.
- Study notes: `RAMDAC_VID_CFG` stores `line_length` as a log2 field; `e3d_setcolreg()` writes both pseudo-palette and hardware CLUT; the file also filters out “secondary output” devices by requiring OF `device_type`.
