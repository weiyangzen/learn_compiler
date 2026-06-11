# Research: sources/bpf-next/drivers/pcmcia/cardbus.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/cardbus.c`
Purpose: minimal CardBus bridge-side helpers used by the PCMCIA core when a socket hosts a 32-bit CardBus card. Important symbols: `cb_alloc()` scans the subordinate PCI bus, sizes/assigns bridge resources, configures IRQ/cacheline values via `cardbus_config_irq_and_cls()`, invokes optional `s->tune_bridge()`, and publishes devices; `cb_free()` removes subordinate devices. Dependencies: PCI core scanning/resource APIs and `struct pcmcia_socket::cb_dev`/`pci_irq`. Integration role: lets `cs.c` treat CardBus insertion/removal as a special case while relying on standard PCI enumeration below the CardBus bridge. Risks/study notes: assumes `s->cb_dev->subordinate` already exists and that all downstream devices share one IRQ; bridge configuration is intentionally thin and defers most policy to PCI core.
