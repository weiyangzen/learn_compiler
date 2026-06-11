# Research: sources/bpf-next/arch/s390/pci/pci.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/pci/pci.c`
- Purpose: core s390 zPCI subsystem management: device discovery, domain allocation, config-space access, BAR/iomap setup, enable/disable/reset flows, FMB measurement buffers, resource registration, and subsystem init.
- Important symbols: global device list/domain bitmap; `zpci_register_ioat()/unregister_ioat()`, `zpci_cfg_load()/store()`, `pci_iomap*()` dual mode (MIO vs FH-cookie), `zpci_setup_bus_resources()`, `zpci_enable_device()/disable_device()/reenable_device()/hot_reset_device()`, `zpci_create_device()/add_device()/deconfigure_device()/device_reserved()`, `pci_base_init()`.
- Dependencies/config: depends on CLP/SCLP firmware interfaces, zPCI instructions, airq/IRQ setup, IOMMU integration, static key `have_mio`, PCI core, and other local subsystem files (`pci_bus.h`, `pci_iov.h`).
- Integration role: architecture implementation of PCI enumeration and low-level function control on s390, bridging firmware-managed PCI functions into Linux PCI core structures.
- Risks: many state transitions depend on external firmware return codes and mutable function handles (`fh`). The iomap fallback path uses synthetic cookie addresses and refcounted `zpci_iomap_start[]`; misuse can corrupt MMIO routing. Reset/re-enable must restore IRQ and IOAT state in the right order.
- Study notes: MIO availability is a runtime static key, not compile-time only. Domain allocation can switch from UID-based assignment to automatic allocation if UID checking was enabled but no UID is provided.
