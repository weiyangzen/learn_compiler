# Research: sources/bpf-next/drivers/fpga/dfl-pci.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/dfl-pci.c`
- Purpose: PCI transport driver for DFL-based FPGA devices. It enables the PCI function, allocates MSI-X vectors, discovers DFL regions, and asks the DFL core to enumerate feature devices.
- Important symbols: PCI ID table `cci_pcie_id_tbl`, IRQ helpers `cci_pci_alloc_irq()` / `cci_pci_create_irq_table()`, DFL discovery paths `find_dfls_by_vsec()` and `find_dfls_by_default()`, enumeration entry `cci_enumerate_feature_devs()`, SR-IOV hook `cci_pci_sriov_configure()`.
- Dependencies: PCI core, DMA mask setup, DFL core APIs from `dfl.h` such as `dfl_fpga_enum_info_*()`, `dfl_fpga_feature_devs_enumerate()`, and PF/VF port reconfiguration helpers.
- Integration role: This is the top-level hardware entry point for many Intel/Silicom accelerator cards. It translates PCI resources and interrupts into DFL enumeration info consumed by `drivers/fpga/dfl.c`.
- Risks: Discovery trusts either Intel VSEC metadata or BAR0 DFH layout; malformed VSEC/BAR metadata returns hard errors. SR-IOV enable/disable depends on released port count matching VF count, so PF/VF orchestration errors surface here.
- Study notes: The two discovery modes matter. VSEC-based discovery is explicit and modern; the fallback walks FME/Port headers directly from BAR0 and FME port-offset registers.
