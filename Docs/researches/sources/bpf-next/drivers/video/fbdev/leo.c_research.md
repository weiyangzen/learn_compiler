# Research: sources/bpf-next/drivers/video/fbdev/leo.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/leo.c`
- Purpose: SBUS framebuffer driver for Sun LEO hardware, with palette updates, blanking, mmap/ioctl support, and hardware setup to coexist with generic cfb drawing.
- Important symbols: MMIO offset constants for multiple LEO subspaces; local MMIO struct overlays (`leo_cursor`, `leo_lx_krn`, `leo_ld_ss0`, etc.); `leo_switch_from_graph()` reprograms drawing state for software fb ops; `leo_setcolreg()`, `leo_blank()`, `leo_init_wids()`, `leo_init_hw()`.
- Dependencies: platform/OF/SBUS infrastructure and helper routines from `sbuslib.h`.
- Integration role: probe maps several discontiguous hardware regions, initializes WID/CLUT state, sets up the screen buffer, registers fb ops, and relies on SBUS helper macros for mmap/ioctl plumbing.
- Risks/study notes: palette updates and blanking serialize on a spinlock and wait for hardware progress bits with busy polling. `leo_pan_display()` is not true panning; it is effectively a guard that also reestablishes software drawing state. The driver assumes fixed mapping sizes such as `0x800000` for framebuffer RAM.
