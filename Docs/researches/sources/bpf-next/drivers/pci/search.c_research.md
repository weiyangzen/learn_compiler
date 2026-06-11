# Research: sources/bpf-next/drivers/pci/search.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/search.c`
- Purpose: core PCI topology/device lookup helpers plus DMA alias enumeration used by IOMMU/DMA setup and generic PCI callers.
- Important symbols:
  - `pci_bus_sem`: global RW semaphore protecting bus/device list traversal.
  - `pci_for_each_dma_alias()`: walks requester-ID aliases from a device up to root, accounting for explicit DMA aliases, bridge translation boundaries, and PCIe/PCI bridge alias rules.
  - `pci_find_bus()` / `pci_find_next_bus()`: iterate root bus list and recurse into `bus->children`.
  - `pci_get_slot()` / `pci_get_domain_bus_and_slot()`: return refcounted `pci_dev *` lookups by BDF.
  - `pci_get_subsys()`, `pci_get_device()`, `pci_get_device_reverse()`, `pci_get_class()`, `pci_get_base_class()`: ID/class iterators built on `bus_find_device{,_reverse}` and `pci_match_one_device()`.
  - `pci_dev_present()`: non-refcounted presence probe over an ID table.
- Dependencies: `linux/pci.h`, driver-core device iteration, global `pci_root_buses`, PCI ID matching helpers, and refcount helpers like `pci_dev_get()/pci_dev_put()`.
- Integration role: shared infrastructure for enumeration, hotplug-aware traversal, driver matching helpers, and DMA alias resolution used outside this file.
- Risks:
  - Refcount discipline is subtle: iterator-style APIs consume/replace `from` and require callers to `pci_dev_put()` returned devices.
  - `pci_dev_present()` is intentionally racy/stale; it is only a hint.
  - `pci_find_next_bus()` returns a bus pointer after dropping the semaphore, so callers do not get a stable reference.
- Study notes: follow `pci_for_each_dma_alias()` carefully; it encodes bridge-type-specific alias semantics and early-stop behavior at `PCI_DEV_FLAGS_BRIDGE_XLATE_ROOT`.
