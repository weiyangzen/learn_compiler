# Research: sources/bpf-next/drivers/pci/ecam.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/ecam.c`
- Purpose: generic ECAM window management and `pci_ecam_ops` implementation for PCI host drivers.
- Important symbols: `pci_ecam_create()` reserves the config resource, maps it either globally or per-bus depending on `CONFIG_64BIT`, and invokes optional platform `ops->init`; `pci_ecam_map_bus()` computes the effective config-space virtual address.
- Dependencies/integration: consumed by many host drivers, including Xilinx variants in this manifest. Uses `struct pci_config_window`, generic config read/write helpers, and the optional `bus_shift` override for nonstandard layouts.
- Risks: bus-range truncation is silent aside from a warning when the requested bus window exceeds resource capacity; on 32-bit, per-bus lazy mapping means add/remove bus hooks matter for correctness.
- Study notes: understand `bus_shift` vs standard `PCIE_ECAM_OFFSET()` math. The exported `pci_generic_ecam_ops` is the baseline implementation most drivers start from.
