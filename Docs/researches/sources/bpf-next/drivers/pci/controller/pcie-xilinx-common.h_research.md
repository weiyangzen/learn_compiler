# Research: sources/bpf-next/drivers/pci/controller/pcie-xilinx-common.h

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx-common.h`
- Purpose: Shared interrupt-number definitions for Xilinx PCIe drivers.
- Important symbols/configuration: Enumerates bit positions for link/error/config/INTx/MSI-related interrupts such as `XILINX_PCIE_INTR_LINK_DOWN`, `XILINX_PCIE_INTR_INTX`, `XILINX_PCIE_INTR_MSI`, and various slave/master error causes.
- Dependencies: Linux PCI and ECAM/platform headers only.
- Integration role: Used by controller-specific drivers like `pcie-xilinx-cpm.c` to build masks, domains, and cause tables without duplicating numbers.
- Risks: `XILINX_PCIE_INTR_PM_PME_RCVD` and `XILINX_PCIE_INTR_MSI` both map to bit 17, so meaning is controller-context-dependent and easy to misuse.
- Study notes: This header is tiny but semantically important because the cause indices drive the IRQ-domain mappings and warning strings.
