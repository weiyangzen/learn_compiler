# Research: sources/bpf-next/drivers/pci/controller/pci-hyperv-intf.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-hyperv-intf.c`
- Purpose: Tiny exported interface layer that lets other drivers use Hyper-V PCI config-block read/write/invalidate callbacks through a shared ops table.
- Important symbols: Global `struct hyperv_pci_block_ops hvpci_block_ops`; exported wrappers `hyperv_read_cfg_blk()`, `hyperv_write_cfg_blk()`, `hyperv_reg_block_invalidate()`.
- Dependencies: Depends on `struct hyperv_pci_block_ops` definition from Hyper-V headers and on `pci-hyperv.c` to populate the ops at module init.
- Integration role: ABI bridge between the main Hyper-V PCI frontend and consumers needing the paravirtual config-block side channel.
- Risks: Returns `-EOPNOTSUPP` if the main Hyper-V PCI driver has not registered the callbacks or has been unloaded.
- Study notes: This file has no controller logic; it is effectively a stable export shim.
