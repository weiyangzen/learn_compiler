# Research: sources/bpf-next/arch/arm/mach-orion5x/pci.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/pci.c`
Purpose: shared PCIe and PCI host-controller implementation for Orion5x. Important symbols include `orion5x_pcie_id()`, config-space access paths with spinlocks, PCIe WA read method for 5181/5182, `orion5x_setup_pci_wins()`, local-bus numbering helpers, `orion5x_pci_sys_setup()/scan_bus()`, `orion5x_pci_map_irq()`, and the root-complex class fixup. Integration role: core enumeration/resource/window setup used by all PCI-capable Orion boards. Risks/study: lots of bus-numbering and window-programming state is implicit; WA mode only supports first 256 bytes of config space.
