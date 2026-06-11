# Research: sources/bpf-next/drivers/mfd/lp8788-irq.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/lp8788-irq.c`
Purpose: IRQ domain and nested interrupt handling for the TI LP8788 MFD.

Important symbols/configuration:
- `struct lp8788_irq_data` tracks the parent `lp8788`, mutex, irq domain, and per-hwirq enable bitmap.
- `_irq_to_addr`, `_irq_to_enable_addr`, `_irq_to_mask`, `_irq_to_val` translate logical interrupt IDs into LP8788 status/mask register layout.
- `lp8788_irq_chip` implements enable/disable and bus lock/sync unlock hooks by writing LP8788 interrupt-enable registers.
- `lp8788_irq_handler()` bulk-reads 3 interrupt status bytes from `LP8788_INT_1` and forwards asserted bits via `handle_nested_irq()`.

Dependencies/integration:
- Depends on shared helpers from `lp8788.c` such as `lp8788_read_multi_bytes()` and `lp8788_update_bits()`.
- `lp8788_irq_init()` creates a linear IRQ domain tied to `dev_fwnode(lp->dev)` and requests a threaded parent IRQ.
- `lp8788_irq_exit()` frees the IRQ and removes the domain.

Risks:
- Handler comment says “reporting only if the irq is enabled”, but the code checks only status bits, not `irqd->enabled[]`; it assumes masked interrupts never appear in status delivery.
- `lp8788_irq_bus_sync_unlock()` ignores the return value from `lp8788_update_bits()`.
- `free_irq(lp->irq, lp->irqdm)` uses `lp->irqdm` as dev_id, while request used `irqd`; that mismatch is suspicious and could break teardown.

Study notes:
- This file is the core interrupt fanout layer for LP8788 child devices.
- The IRQ-domain mapping makes MFD child IRQ resources meaningful without direct hardware IRQ lines per function.
