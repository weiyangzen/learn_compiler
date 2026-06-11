# Research: sources/bpf-next/drivers/i2c/busses/i2c-uniphier.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-uniphier.c`
- Purpose: Older/non-FIFO UniPhier I2C master driver using byte-by-byte interrupt-driven transfers.
- Important symbols/config: small register map (`UNIPHIER_I2C_*`), `uniphier_i2c_xfer_byte()` as the core primitive, `uniphier_i2c_bus_recovery_info`, and timing setup in `uniphier_i2c_hw_init()`.
- Dependencies: platform/MMIO/IRQ/clock, OF `clock-frequency`, I2C recovery helpers, and completion-based wait logic.
- Integration role: adapter operations iterate messages, choose STOP based on last-message or `I2C_M_STOP`, and rely on `i2c_recover_bus()` after timeout or failed STOP.
- Risks: the IRQ handler intentionally avoids touching registers because interrupts are edge-triggered; any missed completion or unexpected hardware behavior can strand the transfer until timeout/recovery.
- Study notes: unlike `i2c-uniphier-f.c`, this driver pushes one byte at a time and interprets status bits after each completion; repeated-start sequencing is implicit across message loop iterations.
