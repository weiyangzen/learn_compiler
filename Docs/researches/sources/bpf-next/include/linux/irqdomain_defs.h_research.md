# Research: sources/bpf-next/include/linux/irqdomain_defs.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqdomain_defs.h`
Purpose: shared enumeration of irqdomain bus tokens used to distinguish multiple domains attached to the same firmware node. Important symbols: `enum irq_domain_bus_token` values like `DOMAIN_BUS_WIRED`, `DOMAIN_BUS_PCI_MSI`, `DOMAIN_BUS_IPI`, `DOMAIN_BUS_DEVICE_MSI`, and `DOMAIN_BUS_WIRED_TO_MSI`. Dependencies: none. Risks/study notes: small but important for domain matching and MSI routing correctness.
