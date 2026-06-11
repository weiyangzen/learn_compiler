# Research: sources/bpf-next/drivers/pci/devres.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/devres.c`
- Purpose: device-managed PCI helper layer for BAR requests, iomaps, cfg-space remaps, MWI, INTx state, and enable/disable lifecycle.
- Important symbols: `struct pcim_addr_devres` unifies region and mapping lifetime tracking; `pcim_enable_device()`, `pcim_iomap[_region|_range]()`, `pcim_request_region()`, `devm_pci_remap_cfg_resource()`, and `pcim_intx()` are the main public APIs here.
- Compatibility layer: `struct pcim_iomap_devres` and `pcim_iomap_table()` preserve the legacy BAR-to-pointer table, but comments mark it deprecated and newer helpers avoid depending on it.
- Dependencies/integration: wraps generic devres plus core PCI helpers like `pci_iomap()`, `pci_request_region()`, `pci_intx()`, and `pci_remap_cfgspace()`. Exported APIs are meant for wide in-tree driver use.
- Risks: API semantics differ across helpers, notably `pcim_iomap()` returning `NULL` while newer helpers often return `IOMEM_ERR_PTR()`; mismatching manual unmap/release calls to the wrong managed acquisition helper will silently do nothing or leak until detach.
- Study notes: this file is more about lifecycle policy than hardware. The `enum pcim_addr_devres_type` split clarifies which combinations of request + mapping are tracked.
