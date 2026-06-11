# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ohci.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ohci.c`
Purpose: virtualizes CS5536 OHCI PCI config-space accesses onto chipset MSRs. Key entry points are `pci_ohci_write_reg()` and `pci_ohci_read_reg()`, handling command/status bits, BAR0 probing/programming, and interrupt routing via `_rdmsr/_wrmsr` plus `USB_MSR_REG`, `GLIU_MSR_REG`, and `DIVIL_MSR_REG` macros. Integration role is as the OHCI function backend selected by the CS5536 PCI VSM layer; main risk is that BAR and interrupt programming are highly register-layout-specific, with magic masks/bit shifts that would be easy to break during refactors.
