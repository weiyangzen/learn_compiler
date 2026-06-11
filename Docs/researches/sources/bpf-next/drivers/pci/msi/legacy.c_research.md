# Research: sources/bpf-next/drivers/pci/msi/legacy.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/legacy.c`
- Purpose: legacy arch fallback for MSI/MSI-X setup/teardown when irqdomains are unavailable. Default weak hooks allocate one MSI at a time unless arch overrides them.
- Important symbols/config: `arch_setup_msi_irqs()` defaults to rejecting multi-MSI for plain MSI; `pci_msi_setup_check_result()` salvages partial MSI-X allocations by counting associated descriptors.
- Dependencies/integration/risk: only active with `CONFIG_PCI_MSI_ARCH_FALLBACKS`. Risk is architecture-specific behavior divergence and partial-allocation semantics that differ from hierarchical domains.
