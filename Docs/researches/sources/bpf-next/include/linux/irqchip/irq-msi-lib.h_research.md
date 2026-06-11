# Research: sources/bpf-next/include/linux/irqchip/irq-msi-lib.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/irq-msi-lib.h`
Purpose: helper declarations for MSI-capable irqdomain selection and per-device MSI info initialization. Important symbols: `MATCH_PCI_MSI`, `MATCH_PLATFORM_MSI`, `msi_lib_irq_domain_select()`, and `msi_lib_init_dev_msi_info()`. Dependencies/config: MSI, irqdomain, and `CONFIG_PCI_MSI`; the bitmask macros mirror `enum irq_domain_bus_token` values. Risks/study notes: very small header, but it sits on a domain-selection boundary where mismatched bus tokens or parent domains could cause silent MSI routing issues.
