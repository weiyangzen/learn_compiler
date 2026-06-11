# Research: sources/bpf-next/drivers/irqchip/irq-loongson-pch-lpc.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-pch-lpc.c`
- Purpose: LPC interrupt controller for Loongson PCH, with static 1:1 legacy IRQ mapping for 16 LPC lines.
- Important symbols: `struct pch_lpc`, `lpc_irq_ack/mask/unmask/set_type`, `lpc_irq_dispatch()`, `pch_lpc_reset()`, `pch_lpc_init()`. `irq_domain_create_legacy()` is central because IRQs 0-15 must stay fixed.
- Dependencies/integration: chains one parent interrupt, exposes a legacy domain to consumers, and stores suspend state via `syscore`. ACPI creates a named fwnode and maps the parent via `irq_create_fwspec_mapping()`.
- Risks: reset clears 18 bits while `LPC_COUNT` is 16; singleton globals (`pch_lpc_priv`, `pch_lpc_handle`); `pch_lpc_init()` returns `-ENOMEM` for multiple failure causes.
- Study notes: unlike most hierarchical irqchips here, this is intentionally legacy-mapped because the block is i8259-compatible from software’s perspective.
