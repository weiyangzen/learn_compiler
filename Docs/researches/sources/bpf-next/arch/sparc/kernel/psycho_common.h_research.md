# Research: sources/bpf-next/arch/sparc/kernel/psycho_common.h

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/psycho_common.h`
- Purpose: shared declarations/macros for Psycho-family PCI controller code.
- Important symbols: `PSYCHO_CONFIG_BASE`, `PSYCHO_CONFIG_ENCODE`, `psycho_pci_config_mkaddr()`, `enum psycho_error_type`, and function prototypes.
- Dependencies/integration: consumed by PCI host-bridge code that needs SPARC Psycho config-space encoding and common error/IOMMU helpers.
- Risks/study notes: the config-space layout comment is ABI-relevant; callers must pass correct bus/devfn/register fields or generate invalid MMIO addresses.
