# Research: sources/bpf-next/arch/sh/drivers/pci/ops-sh7786.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/ops-sh7786.c`
Purpose: PCIe config-space accessor implementation for the SH7786 controller. Key symbols: `sh7786_pcie_config_access()`, `sh7786_pcie_read()`, `sh7786_pcie_write()`, `sh7786_pci_ops`. Dependencies/integration: understands SH7786’s PAR/PDR path and special-cases root-complex self-enumeration via direct register accesses. Risks/study notes: root bus permits only dev 0/1 semantics here; error detection is tied to controller-specific status bits and completer-abort behavior.
