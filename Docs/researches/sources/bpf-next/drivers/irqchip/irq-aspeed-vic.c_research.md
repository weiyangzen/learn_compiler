# Research: sources/bpf-next/drivers/irqchip/irq-aspeed-vic.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-aspeed-vic.c`
- Purpose: top-level Aspeed VIC driver for 64 IRQs on newer Aspeed SoCs.
- Important symbols: `struct aspeed_vic`, `vic_init_hw()`, `avic_handle_irq()`, chip ops `avic_ack_irq()` / `mask` / `unmask`, domain map `avic_map()`.
- Dependencies/integration: root IRQ controller only, installs global `set_handle_irq`, uses DT simple domain creation, and relies on firmware-programmed sense for some sources.
- Behavior notes: source edge/level classification is read from hardware at init and cached in `edge_sources`; handler scans low then high 32-bit status banks and dispatches first pending IRQ repeatedly.
- Risks/study notes: singleton `system_avic` means no multi-instance support; trigger configuration is mostly assumed rather than programmed, except for initial clearing/masking.
