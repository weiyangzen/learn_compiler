# Research: sources/bpf-next/arch/mips/pci/pci-rt3883.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-rt3883.c`
Purpose: RT3883 mixed PCI/PCIe host controller with custom interrupt domain. Key symbols: `struct rt3883_pci_controller`, chained IRQ handler/domain ops, config accessors aware of `pcie_ready`, `rt3883_pci_preinit()`, and `rt3883_pci_probe()`. Dependencies: OF child nodes for interrupt controller and PCI host bridge, Ralink sysc helpers, generic OF PCI range loading, and irqdomain APIs. Integration role: derives enabled mode by scanning DT child devfns, powers/reset blocks, sets BAR/class IDs for both PCI and PCIe sides, creates a 32-line IRQ domain, and registers one controller. Risks/study notes: mode inference depends on DT child slot numbers 1/17/18; if PCIe link training fails, code disables PCIe clock/reset but still supports PCI mode.
