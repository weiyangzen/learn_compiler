# Research: sources/bpf-next/drivers/video/fbdev/chipsfb.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/chipsfb.c`
- PCI fbdev driver for the Chips & Technologies 65550, using fixed VGA/extended-register I/O port programming rather than MMIO register blocks; it exposes a single 800x600 framebuffer in 8bpp or 15-bit/16bpp mode.
- Important symbols/config: port-access macros (`write_xr`, `write_fr`, `write_cr`, etc.); `chipsfb_check_var()` forcing 800x600 and 8/16bpp; `chipsfb_set_par()` selecting palette vs 555 truecolor programming; static register init tables and `chips_hw_init()`; PCI probe `chipsfb_pci_init()` with PowerMac backlight handling. Dependencies are PCI BAR0 framebuffer mapping, legacy VGA I/O space, and optional `CONFIG_PMAC_BACKLIGHT`.
- Risks/study notes: the file explicitly supports only one chip because it drives fixed I/O ports globally; `chipsfb_fix.smem_len` is hard-coded to 1 MiB despite comments describing 2 MiB variants; remove path omits `fb_dealloc_cmap()`, `framebuffer_release()`, and `pci_disable_device()`, so teardown is incomplete; suspend/resume only blanks/unblanks and does not visibly re-run hardware init.
