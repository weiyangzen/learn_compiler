# Research: sources/bpf-next/arch/s390/pci/pci_bus.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_bus.c`
Owns zPCI bus lifetime and the bridge from platform `zpci_dev` objects into Linux PCI core buses. Key paths are `zpci_bus_device_register()`, `zpci_bus_create_pci_bus()`, `zpci_bus_scan_bus()/scan_device()`, `zpci_bus_remove_device()`, refcounted list iteration via `zpci_bus_get_next()`, and per-device DMA window setup in `pci_dma_range_setup()`; dependencies are PCI core scan/remove APIs, MSI parent-domain helpers, DMA-direct offsets, and SR-IOV helpers from `pci_iov.c`. Integration-wise this is the central bus/domain registry for s390 zPCI; main risks are refcount/list races, `devfn` collisions, multifunction/VF topology assumptions, and cleanup asymmetry when slot or bus creation fails. Study note: follow register → create root bus/domain → add `zdev` → scan/remove flow.
