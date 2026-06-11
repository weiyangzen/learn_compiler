# Research: sources/bpf-next/drivers/video/fbdev/tdfxfb.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/tdfxfb.c`
- Purpose: full-featured PCI framebuffer driver for 3Dfx Banshee/Voodoo3/Voodoo5, including mode programming, optional 2D acceleration, hardware cursor, blanking, panning, and optional DDC/I2C.
- Important symbols/config: global knobs `nopan`, `nowrap`, `hwcursor`, `mode_option`, `nomtrr`; default mode templates `tdfx_fix`/`tdfx_var`; major hardware helpers include `do_calc_pll()`, `do_write_regs()`, `banshee_make_room()`, and optional accel ops under `CONFIG_FB_3DFX_ACCEL`.
- Dependencies: heavy use of `video/tdfx.h`, VGA indexed I/O (`video/vga.h`), PCI BAR0/BAR1/BAR2 layout, and optionally bit-banged I2C/DDC for EDID.
- Integration role: `tdfxfb_probe()` removes conflicting apertures, enables PCI, maps MMIO/VRAM/I/O ports, derives VRAM size from hardware registers, optionally probes EDID, picks a mode, allocates cmap, and registers the framebuffer with custom `fb_ops`.
- Risks: many hardware paths encode undocumented assumptions, especially in mode programming and accel; some accel code assumes dimensions stay below 4096; probe has a visible lifecycle asymmetry if `framebuffer_alloc()` fails after `pci_enable_device()`.
- Study notes: `tdfxfb_set_par()` is the core register synthesis path; truecolor uses pseudo-palette entries 0..15 only, while 8bpp programs the DAC directly; cursor glyphs are stored at the end of VRAM and require reserved alignment.
