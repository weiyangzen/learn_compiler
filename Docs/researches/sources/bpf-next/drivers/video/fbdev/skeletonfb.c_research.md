# Research: sources/bpf-next/drivers/video/fbdev/skeletonfb.c

Source group: `group-003502-0472b9b15f9a`
Grouped report: `Docs/researches/groups/group-003502-0472b9b15f9a_research.md`

## `sources/bpf-next/drivers/video/fbdev/skeletonfb.c`
- Purpose: instructional fbdev skeleton showing the expected shape of a framebuffer driver, including lifecycle, mode validation, mode programming, palette handling, accel hooks, probe/remove, and PCI vs platform wiring.
- Important symbols/configuration: `xxxfb_fix` is the default `fb_fix_screeninfo`; `struct xxx_par` is the hardware-private state placeholder; `xxxfb_ops` enumerates the full fbdev surface; `xxxfb_probe()` shows `framebuffer_alloc()`, `fb_find_mode()`, `fb_alloc_cmap()`, and `register_framebuffer()` sequencing; boot/module option flow is via `fb_get_options("xxxfb", ...)` and optional `xxxfb_setup()`.
- Dependencies: core fbdev APIs from `<linux/fb.h>`, PCI/platform buses, aperture conflict removal, optional PM hooks, generic drawing helpers implied by comments (`cfb_*`), and mode database lookup via `fb_find_mode()`.
- Integration role: this file documents the contract between fbcon/fbdev core and a hardware driver, especially the split between `fb_check_var()` validating `var`, `fb_set_par()` committing hardware state, `fb_setcolreg()` managing hardware CLUT and pseudo-palette, and accel callbacks serving fbcon rendering.
- Risks: it is intentionally incomplete and not directly buildable. Several identifiers are placeholders or inconsistent (`pdev` used in PCI probe, missing `xxxfb_read/write/ioctl/mmap`, undefined `pseudo_palette`, `framebuffer_virtual_memory`, `xxxfb_var`, `struct xxxfb_par` typo in PM code). It is useful as API guidance, not as executable code.
- Study notes: useful reference for fbdev invariants: never mutate `info->var` outside `check_var`, do not implement dummy pan/blank callbacks if hardware lacks support, `bits_per_pixel` does not define visual type, and true/directcolor require pseudo-palette handling distinct from hardware palette programming.
