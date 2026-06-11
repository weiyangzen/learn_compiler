# Research: sources/bpf-next/drivers/irqchip/irq-mvebu-sei.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mvebu-sei.c`
- Purpose: Marvell SEI controller exposing both wired AP interrupts and MSI-style CP interrupts on top of a common local cause/mask block.
- Important symbols: `struct mvebu_sei`, root `sei_domain`, AP and CP child domains, `mvebu_sei_ack/mask/unmask`, `mvebu_sei_cp_compose_msi_msg()`, `mvebu_sei_handle_cascade_irq()`, `mvebu_sei_reset()`.
- Dependencies/integration: platform driver with one top-level parent SPI cascade, root linear domain, AP hierarchical wired domain, CP MSI parent domain using `irq-msi-lib`.
- Risks: CP MSI allocator only supports single-vector allocations; AP range and CP range are SoC-capability data, so wrong match data breaks numbering; `irq_set_affinity` is stubbed to `-EINVAL` for root SEI IRQs.
- Study notes: root SEI domain models raw local status bits; AP and CP are just two consumers carved out of different hwirq ranges with different semantics.
