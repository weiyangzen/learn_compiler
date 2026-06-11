# Research: sources/bpf-next/include/linux/sm501-regs.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/sm501-regs.h`
- **Purpose:** Register and bitfield definitions for the Silicon Motion SM501 multifunction chip.
- **Important symbols/configuration:** Base offsets for system config, GPIO, I2C, SSP/UART/USB/DC/ZVPORT/AC97/uC/DMA/2D engine blocks; control bits like `SM501_SYSCTRL_*`, `SM501_MISC_*`, power gates/clocks, display controller registers, cursor regs, CRT/panel control bits, and 2D engine/CSC register offsets.
- **Dependencies:** None beyond the preprocessor; this is a pure register map.
- **Integration role:** Shared low-level hardware contract for drivers touching SM501 power, display, GPIO, I2C, USB, audio, DMA, or 2D engine functionality.
- **Risks:** This file is entirely offset/bitfield ABI. Any mistaken bit use writes hardware state. Several fields are masks with encoded values; mixing raw bit flags and encoded selectors would be easy. No typing or accessor helpers exist here.
- **Study notes:** Read it by subsystem block, not linearly: system/power, GPIO/I2C, display controller, then 2D/CSC. The display block has repeated panel/CRT patterns.
