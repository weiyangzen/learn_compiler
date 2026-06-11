# Research: sources/bpf-next/virt/kvm/irqchip.c

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/irqchip.c`
Provides common in-kernel IRQ routing and injection helpers. Main entry points are route lookup (`kvm_irq_map_gsi()`, `kvm_irq_map_chip_pin()`), userspace MSI injection (`kvm_send_userspace_msi()`), interrupt delivery (`kvm_set_irq()`), and routing table lifecycle (`kvm_init_irq_routing()`, `kvm_set_irq_routing()`, `kvm_free_irq_routing()`).

The file centers on `struct kvm_irq_routing_table`: per-GSI hlist maps plus reverse `chip[irqchip][pin]` lookup. Concurrency uses SRCU for readers and `irq_lock` + RCU replacement for updates, with arch extension hooks `kvm_arch_irq_routing_update()` and `kvm_arch_can_set_irq_routing()`.

Risk/study notes: `kvm_set_irq_routing()` mutates via full table replacement, so error handling/free paths matter; `setup_routing_entry()` forbids duplicate same-chip mappings and non-irqchip fanout patterns; `kvm_set_irq()` aggregates per-route return values but silently ignores negative route handlers, so behavior depends on route callback implementations elsewhere.
