# Research: sources/bpf-next/arch/powerpc/sysdev/tsi108_pci.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/tsi108_pci.c`
- Purpose: TSI108 PCI host-bridge support, including direct config-space access, bridge error clearing, host-bridge setup, and cascaded PCI INTA-D interrupt routing.
- Key symbols/config: config address macro `tsi_mk_config_addr`, direct `pci_ops`, `tsi108_clear_pci_error()`, PCI interrupt router registers, legacy irqdomain for four PCI lines, and `tsi108_irq_cascade()`.
- Dependencies/integration/risks: depends on TSI108 CSR accessors, OF bridge ranges, exception-table guarded loads for config reads, and a parent interrupt source; child interrupt dispatch uses a rotating static mask and temporarily disables the PCI block interrupt until re-enabled by child unmask.
