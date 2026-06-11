# Research: sources/bpf-next/drivers/pci/controller/pcie-xilinx-nwl.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx-nwl.c`
- Purpose: host driver for the NWL Xilinx PCIe bridge, with explicit bridge-register, controller-register, and ECAM windows plus optional PHY/clock management.
- Important symbols: `struct nwl_pcie` captures mapped regions, PHY array, MSI/INTx state, and the reference clock; `nwl_pcie_bridge_init()` performs nearly all hardware bring-up; `nwl_pcie_map_bus()` exposes ECAM directly from `ecam_base`.
- IRQ model: misc IRQ is a normal shared IRQ (`nwl_pcie_misc_handler()`), while INTx and both MSI halves are chained IRQs (`nwl_pcie_leg_handler()`, `nwl_pcie_msi_handler_low/high()`). MSI domain size is `INT_PCI_MSI_NR` = 64, backed by a bitmap allocator.
- Dependencies/integration: requires DT memory resources named `breg`, `pcireg`, `cfg`; named IRQs `intx`, `misc`, `msi0`, `msi1`; optional PHY instances at indices 0..3; clock via `devm_clk_get()`. Uses generic host bridge and MSI parent-domain infrastructure.
- Risks: `nwl_pcie_init_irq_domain()` ignores the return value of `nwl_pcie_init_msi_irq_domain()`, so MSI domain creation failure under `CONFIG_PCI_MSI` can be deferred into later failures; `nwl_wait_for_link()` only waits for PHY-ready, while normal config-access validity checks use a different link bit.
- Study notes: the bridge init sequence is register-heavy but structured: validate capabilities, program translation bases, enable message filtering, wait for link, enable ECAM, then arm misc/INTx/MSI sources.
