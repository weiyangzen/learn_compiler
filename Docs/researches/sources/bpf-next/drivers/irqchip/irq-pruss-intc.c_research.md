# Research: sources/bpf-next/drivers/irqchip/irq-pruss-intc.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-pruss-intc.c`
- Purpose: TI PRU-ICSS interrupt controller driver mapping PRUSS system events to channels and host interrupts, then to Linux IRQs.
- Important symbols: `struct pruss_intc` tracks mapping/reference counts for `event_channel` and `channel_host`; `pruss_intc_map()/unmap()` program CMR/HMR plus enable/clear registers; `pruss_intc_validate_mapping()` enforces stable event→channel→host assignments; `pruss_intc_irq_handler()` drains HIPIR for each chained host interrupt.
- Dependencies/config: platform driver, OF match data for SoC limits, linear irqdomain, chained parent IRQs, module refcount hooks via `irq_request_resources`/`irq_release_resources`.
- Integration role: child clients describe `<sys_event channel host>` in their interrupt spec; this driver validates and materializes the hardware routing, then demuxes host IRQs back into per-event Linux IRQs.
- Risks: mapping state is mutable and reference-counted, so mismatched client specs can yield `-EBUSY`; `unmap` assumes bookkeeping symmetry; manual ACK path in chained handler is a fallback for unmapped pending system events.
- Study notes: this file is more than a simple mask/unmask irqchip; it is also a resource allocator for the PRUSS routing fabric.
