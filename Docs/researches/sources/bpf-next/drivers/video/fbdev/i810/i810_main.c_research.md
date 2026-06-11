# Research: sources/bpf-next/drivers/video/fbdev/i810/i810_main.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/i810_main.c`
- Purpose: main Intel 810/815 PCI fbdev driver. It handles PCI/resource setup, AGP-backed framebuffer allocation, mode validation/programming, palette/DAC management, cursor support, fb hooks, and suspend/resume.
- Important symbols/configuration: module/boot params (`vram`, `voffset`, `bpp`, `xres`, `yres`, `accel`, `mtrr`, `sync`, `extvga`, `dcolor`, `ddc3`, `mode_option`); PCI ID table `i810fb_pci_tbl`; state-save/restore helpers (`i810_save_*`, `i810_restore_*`); mode pipeline (`i810_round_off()`, `i810_check_params()`, `decode_var()`, `i810fb_set_par()`).
- Dependencies: deep use of fbdev core, PCI, AGP, VGA save/restore helpers, optional I2C/DDC support, and timing/watermark backends from `i810_dvt.c` or `i810_gtf.c`. MMIO register constants come from `i810_regs.h`.
- Integration role: owns `fb_ops`, wires in accel functions from `i810_accel.c`, allocates the AGP ring/cursor heaps, chooses initial modes from EDID/modelists/boot options, and exposes the device as `i810fb`.
- Risks/study notes: this is legacy hardware code with extensive raw register sequencing and shared global module parameters. Power management unbinds/rebinds AGP memory. `i810fb_setcolreg()` has special DirectColor handling and also populates `pseudo_palette`; color bugs often cross this path and the DAC programming path. `i810fb_check_var()` hard-disables interlace/doublescan in some configurations.
