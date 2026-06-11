# Research: sources/bpf-next/drivers/pci/xen-pcifront.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pci/xen-pcifront.c`
Purpose: Xen PV PCI frontend that proxies config/MSI/AER operations to a backend domain over xenbus/shared ring state. Important symbols: `struct pcifront_device` owns xenbus state, shared page, event channel, IRQ, root bus list, and AER work item; `do_pci_op()` is the core synchronous RPC path; `pcifront_bus_read()`/`pcifront_bus_write()` implement `struct pci_ops`; MSI/MSI-X hooks populate `struct xen_pci_frontend_ops`; `pcifront_connect()`/`pcifront_detach_devices()` manage bus enumeration from backend-published roots. Dependencies: xenbus, event channels, grant tables, Xen PCI protocol structs (`xen/interface/io/pciif.h`), PCI core scan/remove APIs, workqueues, and optional MSI support. Integration role: creates synthetic PCI root buses in a guest and lets normal Linux PCI enumeration/drivers operate on devices exposed by Xen pciback. Risks/study notes: `do_pci_op()` serializes on `sh_info_lock` and polls with timeouts, so backend stalls surface as guest-visible failures; AER and config operations share an event channel and need explicit rescheduling; only one global frontend instance is allowed via `pcifront_dev`.
