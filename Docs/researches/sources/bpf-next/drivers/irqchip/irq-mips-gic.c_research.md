# Research: sources/bpf-next/drivers/irqchip/irq-mips-gic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mips-gic.c`
- Purpose: full-featured MIPS GIC driver for local/shared interrupts, affinity routing, cluster-aware programming, and optional IPI allocation from shared interrupts.
- Important symbols: global `mips_gic_base`, `pcpu_masks`, `gic_handle_local_int()/gic_handle_shared_int()`, mask/unmask/ack/type/affinity callbacks, domain ops, `gic_register_ipi_domain()`, `gic_of_init()`.
- Dependencies/integration: depends heavily on MIPS CPS/CM accessors, VEIC/EIC mode, CPU hotplug, OF properties like `mti,reserved-cpu-vectors` and optional reserved IPI vectors.
- Risks: substantial global mutable state; multi-cluster redirection requires careful lock discipline with `gic_irq_lock_cluster()`/CM redirect block; several paths rely on remote-cluster register programming matching current effective affinity.
- Study notes: separate notions matter: local vs shared hwirq spaces, CPU pin vs vector, cluster-local vs redirected register access, and Linux IPI allocation carved from shared interrupts.
