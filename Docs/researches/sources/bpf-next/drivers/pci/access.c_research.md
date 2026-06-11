# Research: sources/bpf-next/drivers/pci/access.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/access.c`
- Purpose: central PCI config-space access layer. It wraps raw bus ops with alignment checks, serialization, generic MMIO access helpers, user-facing config blocking, and PCIe capability accessors.
- Important symbols: global `pci_lock`; `pci_bus_read/write_config_{byte,word,dword}`; `pci_generic_config_{read,write}` and `*_read32/*_write32`; `pci_cfg_access_lock/trylock/unlock`; `pcie_capability_*`; and device-level `pci_read/write_config_*`.
- Dependencies/integration: relies on `struct pci_bus::ops`, `map_bus()`, `pcibios_err_to_errno()`, PCIe type helpers, and per-device `pcie_cap_lock`. `CONFIG_PCI_LOCKLESS_CONFIG` disables the global config lock macros.
- Risks/study notes: `pci_generic_config_write32()` warns about possible adjacent RW1C corruption when emulating sub-dword writes with RMW; that is an ABI/hardware correctness hazard. The user-access blocking path uses a single global waitqueue and per-device `block_cfg_access`, so suspend/reset paths likely depend on it.
