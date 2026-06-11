# Research: sources/bpf-next/drivers/irqchip/irq-atmel-aic-common.h

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic-common.h`
- Purpose: interface layer shared by `irq-atmel-aic.c` and `irq-atmel-aic5.c`.
- Exposed APIs: trigger programming (`aic_common_set_type`), priority programming (`aic_common_set_priority`), OF IRQ translation (`aic_common_irq_domain_xlate`), shared domain creation (`aic_common_of_init`), and RTC/RTT fixups.
- Integration role: keeps the per-controller `.c` files focused on register layout and runtime behavior while centralizing DT parsing and policy checks.
- Study notes: header is intentionally thin; all meaningful semantics live in the common implementation file.
