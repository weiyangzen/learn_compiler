# Research: sources/bpf-next/drivers/uio/uio_pdrv_genirq.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/uio/uio_pdrv_genirq.c`
- Purpose: generic platform-device UIO driver that disables IRQs in the interrupt controller and lets userspace acknowledge hardware and re-enable interrupts.
- Important symbols: `struct uio_pdrv_genirq_platdata`, `UIO_IRQ_DISABLED`, `uio_pdrv_genirq_handler()`, `uio_pdrv_genirq_irqcontrol()`, runtime PM open/release hooks.
- Dependencies/integration: supports platform data or firmware-node/devicetree-created `uio_info`; collects `IORESOURCE_MEM` resources into UIO maps; optionally matches OF devices via module parameter `of_id`.
- Risks/study notes: shared IRQs are rejected; correctness depends on userspace properly acknowledging the device before reenabling IRQs; runtime PM calls ignore `pm_runtime_get_sync()` error handling; level-triggered IRQs get `IRQ_DISABLE_UNLAZY` to avoid immediate retrigger storms.
