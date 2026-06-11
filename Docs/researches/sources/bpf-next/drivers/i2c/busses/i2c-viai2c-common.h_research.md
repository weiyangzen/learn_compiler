# Research: sources/bpf-next/drivers/i2c/busses/i2c-viai2c-common.h

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-common.h`
- Purpose: Shared ABI/header for VIAI2C-family drivers, defining register offsets, bit fields, platform/mode enums, `struct viai2c`, and common helper prototypes.
- Important symbols/config: `VIAI2C_REG_*`, `VIAI2C_CR_*`, `VIAI2C_TCR_*`, `VIAI2C_ISR_*`, `VIAI2C_TIMEOUT`, platform IDs (`VIAI2C_PLAT_WMT`, `VIAI2C_PLAT_ZHAOXIN`), and mode IDs (`BYTE_MODE`, `FIFO_MODE`).
- Dependencies: standard kernel headers for MMIO, I2C, IRQ, platform devices, and delay helpers.
- Integration role: centralizes the hardware contract shared between `i2c-viai2c-common.c`, Wondermedia, and Zhaoxin frontends.
- Risks: `struct viai2c` exposes many mutable fields used directly by platform code; state coupling is tight and not strongly encapsulated.
- Study notes: this file is the quickest way to understand shared register semantics and what common state the platform-specific drivers are expected to maintain.
