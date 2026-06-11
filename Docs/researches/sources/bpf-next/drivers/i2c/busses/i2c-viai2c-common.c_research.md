# Research: sources/bpf-next/drivers/i2c/busses/i2c-viai2c-common.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-common.c`
- Purpose: Shared transfer core for VIA/Wondermedia/Zhaoxin platform I2C controllers, providing wait, init, byte-mode transfer, and IRQ-side progression helpers.
- Important symbols/config: `viai2c_wait_bus_not_busy()`, `viai2c_xfer()`, `viai2c_irq_xfer()`, and shared state fields in `struct viai2c` such as `msg`, `xfered_len`, `ret`, `last`, and `platform`.
- Dependencies: the companion header’s register definitions, platform-specific interrupt handlers in per-platform drivers, and Linux completion-based waits.
- Integration role: platform drivers call `viai2c_init()` for common allocation/mapping, use `viai2c_xfer()` as their adapter algorithm in byte mode, and delegate IRQ progress to `viai2c_irq_xfer()`.
- Risks: platform-specific conditionals are pervasive, especially around `I2C_M_NOSTART` and when `CPU_RDY` must be asserted; a mismatch between ISR behavior and these helpers would break transfers.
- Study notes: write/read helpers program `CR`/`TCR`, arm a completion, and then sleep until the ISR advances `xfered_len` through `viai2c_irq_xfer()`.
