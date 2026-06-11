# Research: sources/bpf-next/include/linux/irqchip/arm-gic-v5.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-gic-v5.h`
Purpose: new ARM GICv5 register definitions and shared state for IRS/ITS/IWB/LPI handling, plus some virtualization scaffolding. Important symbols: IRQ/INTID encoding macros, IRS/ITS/IWB register maps and field masks, `struct gicv5_chip_data`, `struct gicv5_irs_chip_data`, `gicv5_wait_for_op*()` polling helpers, and declarations for LPI/IRS/ITS probe and management routines. Dependencies: `iopoll`, cacheflush, SMP/sysreg arch headers, fwnodes, irqdomains, device tree, and KVM-adjacent virtual PE/device-table structures. Risks/study notes: this is highly hardware-contract-heavy and notably recent (`Copyright 2025`), so consumers must be careful about bitfield evolution; the polling helpers show timeout/error reporting patterns worth tracing in the implementation.
