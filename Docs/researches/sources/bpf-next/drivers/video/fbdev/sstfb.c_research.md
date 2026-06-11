# Research: sources/bpf-next/drivers/video/fbdev/sstfb.c

Source group: `group-003502-0472b9b15f9a`
Grouped report: `Docs/researches/groups/group-003502-0472b9b15f9a_research.md`

## `sources/bpf-next/drivers/video/fbdev/sstfb.c`
- Purpose: PCI fbdev driver for 3dfx Voodoo Graphics/Voodoo2, handling board bring-up, DAC detection/programming, PLL calculation, VGA pass-through control, mode validation/programming, and optional sysfs/ioctl control of pass-through.
- Important symbols/configuration: module params `vgapass`, `mem`, `clipping`, `gfxclk`, `slowpci`, and `mode_option` shape hardware init; `struct sst_spec voodoo_spec[]` captures per-chip defaults; DAC access is abstracted through `struct dac_switch dacs[]`; `sst_calc_pll()` computes DAC PLL divisors; `sstfb_check_var()` enforces severe hardware timing/tiling limits; `sstfb_set_par()` writes the FBI and DAC registers for the chosen mode.
- Dependencies: aperture conflict removal, PCI config-space writes, direct MMIO to FBI registers, DAC-specific protocols from `<video/sstfb.h>`, and generic fbdev helpers/mode database.
- Integration role: probe enables PCI, reserves MMIO and framebuffer apertures, maps them, initializes hardware (`sst_init()`), autodetects VRAM size, picks a mode with `fb_find_mode()`, validates/programs it, allocates a cmap, and registers fbdev. Sysfs plus private ioctl expose VGA pass-through state at runtime.
- Risks: code directly manipulates delicate legacy hardware state; comments explicitly note busy-waiting in `sst_wait_idle()`, incomplete failure recovery, and missing monitor timing validation. Only 16bpp is supported in practice despite older comments mentioning deeper modes. Some acceleration code exists but is compiled out with `#if 0`, so advertised capabilities are conservative. VRAM autodetect writes magic values into framebuffer memory.
- Study notes: Voodoo1 and Voodoo2 differ materially in tile geometry, timing field widths, and extra control registers (`FBIINIT5/6`), and the driver encodes those differences throughout `check_var()` and `set_par()`. DAC detection works by temporarily remapping FBI init registers to DAC access and probing AT&T, TI, or ICS-specific signatures before selecting the proper PLL/video-mode programming callbacks.
