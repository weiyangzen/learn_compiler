# Research: sources/bpf-next/drivers/i2c/busses/i2c-exynos5.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-exynos5.c`
- Purpose: Samsung Exynos HS-I2C driver supporting several hardware variants with FIFO-based auto mode, IRQ-driven transfers, bus recovery, and an atomic polling fallback.
- Important symbols/configuration: `struct exynos_hsi2c_variant` distinguishes Exynos5/7/AutoV9/8895 FIFO depth and status semantics; `exynos5_i2c_set_timing()` derives timing registers from clocks and variant rules; `clock-frequency` selects `op_clock`; `xfer_atomic` disables IRQs and polls the same state machine.
- Dependencies: platform clocks/MMIO/IRQ, OF match data, completions, and Linux I2C core.
- Integration role: `exynos5_i2c_message_start()` configures FIFO thresholds, address, transfer direction, and auto-run; `exynos5_i2c_irq()` drains/fills FIFOs and completes transfers; suspend/resume reprograms clocks and controller state in noirq phase.
- Risks: timing math is variant-specific and nontrivial, especially for high-speed and Exynos8895/AutoV9 formulas; transfer completion combines FIFO progress with a software `trans_done` latch because hardware status can be transient/read-cleared; newer variants attempt stuck-bus recovery, so regressions around manual-vs-auto mode transitions are easy to introduce.
