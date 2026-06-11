# Research: sources/bpf-next/drivers/irqchip/irq-al-fic.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-al-fic.c`
- Purpose: driver for Amazon Annapurna Labs Fabric Interrupt Controller in wired-parent mode.
- Important symbols: `struct al_fic`, `al_fic_irq_set_type()`, `al_fic_irq_handler()`, `al_fic_register()`, `al_fic_wire_init()`.
- Dependencies/integration: uses generic-chip irqdomain helpers, DT mapping for parent IRQ and MMIO, and chained interrupt delivery.
- Behavior notes: one FIC instance manages 32 inputs; all inputs on a given FIC must share either level-high or rising-edge semantics, chosen on first configuration and enforced afterward.
- Risks/study notes: mixed trigger types on one controller are rejected by design; init masks all interrupts and clears pending cause before registration.
