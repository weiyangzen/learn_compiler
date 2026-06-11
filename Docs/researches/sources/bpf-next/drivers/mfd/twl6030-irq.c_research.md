# Research: sources/bpf-next/drivers/mfd/twl6030-irq.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/twl6030-irq.c`
Purpose: MFD-side interrupt demultiplexer for TWL6030/TWL6032 PMICs. It reads the PIH interrupt status bytes over I2C, maps set bits to nested Linux IRQs, and manages suspend/wake behavior for the parent IRQ.

Important symbols/configuration:
- `TWL6030_NR_IRQS` limits the linear IRQ domain to 20 Linux child IRQs even though the status space is 24 bits wide.
- `twl6030_interrupt_mapping[]` and `twl6032_interrupt_mapping[]` translate PIH status bits into module interrupt offsets; the DT match table selects one mapping via `.data`.
- `struct twl6030_irq` holds parent IRQ state, wake accounting (`wakeirqs`), notifier, dummy `irq_chip`, and `irq_domain`.
- `twl6030_irq_thread()` is the threaded top-level handler; it burst-reads `REG_INT_STS_A..C`, rewrites unreliable VBUS indication, calls `irq_find_mapping()` plus `handle_nested_irq()`, then clears status with a single-byte write.
- `twl6030_interrupt_mask()` / `twl6030_interrupt_unmask()` are exported helpers for child code to modify PIH mask registers.

Dependencies and integration role:
- Depends on TWL core I2C helpers (`twl_i2c_read*`, `twl_i2c_write*`), Linux IRQ domain APIs, PM notifier APIs, and OF matching.
- Acts as the IRQ root for TWL child devices: children receive mapped nested IRQs while this file owns the physical interrupt line and suspend/wake policy.

Risks:
- `twl6030_exit_irq()` calls `free_irq(twl6030_irq->twl_irq, NULL)` although registration used `twl6030_irq` as `dev_id`; that mismatch is visible here.
- The 24-bit status space vs `TWL6030_NR_IRQS == 20` means some mapping-table entries cannot be represented in the created domain unless offsets alias into the first 20 hardware IRQ numbers.
- Cleanup is intentionally incomplete: the IRQ domain and child descriptors are leaked by design on remove.
- Mask/unmask helpers read from `REG_INT_STS_A + offset`; correctness depends on external register layout constants.

Study notes:
- Good example of older MFD IRQ fanout before `regmap_irq`.
- Suspend handling is split: child wake requests only increment/decrement an atomic counter; actual `enable_irq_wake()` is deferred to a PM notifier.
