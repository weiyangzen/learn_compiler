# Research: sources/bpf-next/drivers/video/fbdev/arkfb.c

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/arkfb.c`
Purpose: PCI framebuffer driver for the ARK 2000PV with ICS5342 DAC. It uses the kernel’s SVGA/VGA helper infrastructure for timing, format matching, register save/restore, tile ops, and mode programming.

Important symbols/configuration:
- `struct arkfb_info` keeps DAC state, saved VGA register image (`vgastate`), open/refcount serialization, and pseudo-palette.
- `arkfb_formats[]` defines supported logical formats, including text mode, 4bpp packed and interleaved planar, 8bpp pseudocolor, and 16/24/32bpp truecolor.
- `ark_timing_regs` plus the `ark_*_regs` arrays describe how generic timings map into ARK CRT register bits.
- Specialized rendering paths exist for 4bpp: `arkfb_iplan_imageblit`, `arkfb_iplan_fillrect`, `arkfb_cfb4_imageblit`; fallback is standard `cfb_*`.
- DAC support is abstracted behind `struct dac_info`/`dac_ops`; the visible implementation is `ics5342_*` with PLL computation via `svga_compute_pll()`.
- `arkfb_set_par()` is the mode programming core: it configures VGA defaults, ARK extended regs, FIFO threshold, offset, DAC mode, pixel clock, timings, and clears VRAM.

Dependencies:
- Linux VGA/SVGA helper stack: `<linux/svga.h>`, `save_vga/restore_vga`, `svga_match_format`, `svga_check_timings`, `svga_set_timings`, tile helpers, `vgastate`.
- PCI and aperture helpers, plus write-combining setup via `arch_phys_wc_add/del`.
- Direct VGA IO ports via `vga_r*`/`vga_w*`.

Integration role:
- Registered as a normal PCI driver matching `PCI_DEVICE(0xEDD8, 0xA099)`.
- Enforces “primary VGA only” with `svga_primary_device()` because it lacks VGA arbitration.
- Uses fbdev open/release to save and restore VGA hardware state around active use.

Risks:
- Secondary devices are explicitly ignored, so multi-VGA scenarios are intentionally unsupported.
- Many fast paths assume 8-pixel alignment or specific 4bpp layouts and silently fall back only in some cases.
- `arkfb_set_par()` programs many chipset-specific registers directly; debugging bad modes requires understanding both SVGA helper semantics and ARK extensions.
- Suspend/resume only reprograms hardware when `ref_count != 0`, which matches its open/save model but means state assumptions are user-count sensitive.

Study notes:
- The most useful way to read this file is by layers: format/timing tables -> DAC abstraction -> fb ops -> PCI probe.
- The driver is a good example of how old PCI VGA fbdev drivers reuse shared SVGA helper code instead of open-coding full mode math.
