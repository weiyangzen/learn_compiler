# Research: sources/bpf-next/drivers/gpio/gpio-timberdale.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-timberdale.c`
- Purpose: Timberdale FPGA GPIO driver with simple register GPIO operations and legacy chained IRQ support.
- Important symbols/config: `struct timbgpio`, `timbgpio_update_bit()`, `last_ier` shadow, hardcoded register map, per-line IRQ installation with `irq_set_chip_and_handler()`.
- Dependencies/integration: relies on platform data for pin count, base numbering, and IRQ base; optional parent IRQ drives a manual interrupt fanout.
- Risks/study notes: interrupt handling is legacy and depends on preallocated Linux IRQ numbers; `last_ier` exists specifically to work around hardware versions that corrupt the interrupt-enable register on concurrent interrupts.
