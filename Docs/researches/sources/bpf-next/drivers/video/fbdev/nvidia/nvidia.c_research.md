# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nvidia.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nvidia.c`
- Purpose: top-level `nvidiafb` PCI fbdev driver. It owns probing, parameter parsing, mode validation/programming, palette updates, cursor handling, panning, blanking, suspend/resume, framebuffer registration, and wiring in optional accel/backlight.
- Important symbols/config: module params `flatpanel`, `fpdither`, `forceCRTC`, `hwcur`, `noaccel`, `noscale`, `paneltweak`, `vram`, `bpp`, `reverse_i2c`, `nomtrr`, `backlight`, `mode_option`; lifecycle `nvidiafb_probe()`, `nvidia_set_fbinfo()`, `nvidiafb_set_par()`, `nvidiafb_remove()`; mode helpers `nvidia_calc_regs()`, `nvidia_init_vga()`, `nvidia_save_vga()`, `nvidia_write_regs()`.
- Dependencies: everything under `nvidia/`, PCI, fbdev helpers, VGA save/restore, optional PowerMac boot text update, optional backlight/I2C support, write-combining via `arch_phys_wc_add`.
- Integration role: central orchestrator. It detects architecture, allocates/mappings resources, calls `NVCommonSetup()`, exposes `fb_ops`, and switches between software and hardware acceleration based on `var.accel_flags`.
- Risks: raw MMIO and VGA programming with many chipset heuristics; some resource unwinding paths collapse to `-ENODEV` regardless of root cause; VRAM is capped and partitioned manually into usable FB, scratch, cursor, and DMA space; hardware cursor/color-map handling depends on current mode and palette layout.
- Study notes: the main execution chain is `probe -> NVCommonSetup -> nvidia_set_fbinfo -> register_framebuffer`, then `fb_set_par` drives actual hardware programming. The file also shows how fbdev-era drivers mix mode-setting, cursor, PM, and acceleration policy in one module.
