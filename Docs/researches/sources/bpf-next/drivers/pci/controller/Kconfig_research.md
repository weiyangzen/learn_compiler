# Research: sources/bpf-next/drivers/pci/controller/Kconfig

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/Kconfig`
- Purpose: menu of PCI host/controller drivers outside the generic PCI core.
- Important configuration: per-SoC host/endpoint drivers such as `PCI_AARDVARK`, `PCIE_APPLE`, `PCIE_BRCMSTB`, `PCI_HOST_GENERIC`, `VMD`, `PCI_MVEBU`, `PCIE_MEDIATEK*`, `PCIE_XILINX*`, `PCI_LOONGSON`, `PCIE_ASPEED`, and submenus for Cadence/DWC/Mobiveil/PLDA.
- Dependencies/integration: options encode platform constraints (`ARCH_*`, `OF`, `ACPI`, `PCI_MSI`, `PCI_ENDPOINT`) and often select shared support like `PCI_HOST_COMMON`, `PCI_BRIDGE_EMUL`, `IRQ_MSI_LIB`, or `PCI_PWRCTRL_GENERIC`.
- Risks/study notes: this file is the controller taxonomy. Shared IP families are split between generic support and glue drivers; several controllers support both host and endpoint mode through paired symbols.
