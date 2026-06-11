# Research: sources/bpf-next/drivers/video/fbdev/pm3fb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/pm3fb.c`
- Purpose: PCI fbdev driver for 3DLabs Permedia3 with MMIO mode programming, acceleration, hardware cursor, and DAC clock setup.
- Important symbols/configuration: module/boot params `mode_option`, `noaccel`, `nomtrr`, `hwcursor`; private state `struct pm3_par`; engine helpers `PM3_READ_REG`, `PM3_WRITE_REG`, `PM3_WAIT`, `PM3_WRITE_DAC_REG`; accel init `pm3fb_init_engine()` and mode writer `pm3fb_write_mode()`.
- Dependencies: PCI, `video/pm3fb.h`, fb modedb, write-combining APIs.
- Integration role: similar in shape to `pm2fb`, but with PM3-specific 2D engine setup, memory-size probing, and DAC programming.
- Risks: `pm3fb_fix` is global mutable state; `pm3fb_size_memory()` probes VRAM by writing patterns across the aperture and relies on wraparound behavior; probe/remove do not call `pci_disable_device()`, unlike `pm2fb`; accelerated ops are unsynchronized MMIO sequences.
- Study notes: `pm3fb_check_var()` normalizes channel layouts for 8/16/32bpp, while `pm3fb_write_mode()` handles sync inversion quirks called out for Oxygen VX1-class boards.
