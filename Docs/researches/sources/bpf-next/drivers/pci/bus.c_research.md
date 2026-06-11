# Research: sources/bpf-next/drivers/pci/bus.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/bus.c`
- Purpose: PCI bus-level resource bookkeeping, bridge-window allocation, device publication, and recursive bus walking.
- Important symbols: resource list helpers (`pci_add_resource*`, `pci_bus_add/remove_resource*`, `devm_request_pci_bus_resources()`), allocation (`pci_bus_alloc_resource()`), clipping (`pci_bus_clip_resource()`), device start (`pci_bus_add_device(s)`), and walkers (`pci_walk_bus*`).
- Dependencies/integration: interacts with host-bridge windows, generic resource APIs, OF node creation, sysfs/proc attachment, runtime PM, final fixups, and `pci_bus_sem` for topology walks.
- Risks/study notes: address allocation is bus-address aware via `pcibios_resource_to_bus()`/`pcibios_bus_to_resource()`, which matters for non-identity host bridges. `pci_bus_add_device()` sequences fixups, state save, PM enable, and driver probing, so ordering is deliberate.
