# Research: sources/bpf-next/drivers/irqchip/irq-or1k-pic.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-or1k-pic.c`
- Purpose: OpenRISC CPU-local PIC driver with three hardware behavior profiles: generic level, generic edge, and OR1200-specific level semantics.
- Important symbols: `struct or1k_pic_dev` bundles `irq_chip`, flow handler, and default flags; `or1k_pic_{mask,unmask,ack,mask_ack}` manipulate `SPR_PICMR/PICSR`; `or1k_pic_or1200_*` handles the OR1200 latch-clear quirk; `pic_get_irq()` scans pending bits with `ffs()`.
- Dependencies/config: uses OpenRISC SPR accessors `mfspr/mtspr`, Linux irqdomain APIs, OF matching via `IRQCHIP_DECLARE()`, and optional SMP path in `or1k_irq_flow_handler()`.
- Integration role: creates a 32-line root irqdomain, installs `set_handle_irq(or1k_pic_handle_irq)`, and dispatches hardware IRQs through `generic_handle_domain_irq(root_domain, irq)`.
- Risks: `root_domain` is global and assumes a single root PIC instance; `irq_domain_create_linear()` result is not checked; `or1k_pic_edge.flags` still uses `IRQ_LEVEL`, which is worth re-reading against kernel expectations; OR1200 clear-on-zero behavior is easy to regress.
- Study notes: the SMP wrapper is the main special case here because per-CPU/IPI distinction is unavailable at map time; compare this file with other CPU-local irqchips that defer handler choice until request time.
