# Research: sources/bpf-next/drivers/video/fbdev/cyber2000fb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/cyber2000fb.c`
Full PCI fbdev driver for Intergraphics CyberPro 2000/2010/5000 chips: it owns MMIO/VGA register programming, accelerated fill/copy/sync paths, mode validation/programming, palette handling, optional DDC/I2C bit-banged buses, suspend/resume, and PCI probe/remove. Core symbols are `struct cfb_info`, `cyber2000fb_ops`, the `par_info` mode-programming helper, `cyber2000fb_decode_clock()`, `cyber2000fb_decode_crtc()`, `cyberpro_common_probe()`, and the PCI driver table/init path. Dependencies include `cyber2000fb.h`, fbdev core, PCI, i2c-algo-bit, and platform-specific MMIO-enable logic; visible risks are the use of `BUG()`/`BUG_ON()` for unsupported-but-runtime-reachable mode state, BIOS/platform assumptions for memory/clock setup, and unlocked `func_use_count` extreg reference tracking.
