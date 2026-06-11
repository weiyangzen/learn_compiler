# Research: sources/bpf-next/drivers/irqchip/irq-loongson-pch-msi.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-pch-msi.c`
- Purpose: MSI allocator/domain layer for Loongson PCH MSI vectors, allocating hwirq regions from a bitmap and composing doorbell messages.
- Important symbols: `struct pch_msi_data`, `pch_msi_allocate_hwirq()/free_hwirq()`, `pch_msi_compose_msi_msg()`, `pch_msi_middle_domain_alloc/free`, `pch_msi_parent_ops`, `pch_msi_init()`.
- Dependencies/integration: builds an intermediate MSI parent domain over an existing parent IRQ domain using `msi_create_parent_irq_domain()`, and relies on `irq-msi-lib` selection/init helpers.
- Risks: `nr_pics` and `pch_msi_handle[]` are global shared state; `middle_domain_alloc` allocates parent IRQs one-by-one and frees partial state on error, so correctness depends on that unwind path; ACPI lookup by PCI segment depends on external `msi_group[]`.
- Study notes: the split between “middle domain” and parent domain is standard Linux MSI stacking; hardware doorbell address is fixed per PIC, while vector number comes from allocated `hwirq`.
