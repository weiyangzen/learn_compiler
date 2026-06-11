# Research: sources/bpf-next/drivers/irqchip/irq-riscv-imsic-platform.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-platform.c`
- Purpose: Platform/MSI-domain side of IMSIC, allocating per-CPU vectors, composing MSI messages, and handling affinity/move operations.
- Important symbols: `imsic_vector_alloc/free()` are consumed through this layer; `imsic_irq_set_affinity()` performs two-step moves for non-atomic MSI updates; `imsic_irq_domain_alloc()` assigns a vector and binds it to `handle_edge_irq`; `imsic_msi_parent_ops` integrates IMSIC as a parent MSI domain.
- Dependencies/config: MSI lib helpers, PCI/platform MSI integration, vector state helpers from `irq-riscv-imsic-state.h`, SMP-aware affinity rules.
- Integration role: creates the base MSI parent irqdomain that downstream MSI users or APLIC-MSI attach to.
- Risks: move logic is subtle and relies on later cleanup/synchronization in the state layer; multi-MSI allocation is explicitly unsupported; deferred move requirements depend on downstream irqchip flags.
- Study notes: this file explains why IMSIC needs a custom vector allocator instead of simple one-vector-per-IRQ bookkeeping.
