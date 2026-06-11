# Research: sources/bpf-next/drivers/xen/xen-pciback/passthrough.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/passthrough.c`
- Purpose: implements the “passthrough” backend’s bookkeeping for exported PCI devices and visible PCI roots.
- Important symbols/configuration: `struct passthrough_dev_data` owns the protected `dev_list`; backend methods are assembled into `xen_pcibk_passthrough_backend`.
- Dependencies/integration: depends on `pcistub_put_pci_dev`, `struct xen_pcibk_device`, callback-based publishing (`publish_pci_dev_cb`, `publish_pci_root_cb`), and PCI topology metadata (`pci_domain_nr`, `bus->self`, `devfn`).
- Risks: list management is simple but central; reference release must match pcistub acquisition elsewhere. Root publishing deliberately hides parent bridges if they are themselves exported, so topology exposure depends on consistent device-list contents.
- Study notes: the backend interface here is mostly CRUD: add/get/find/release devices plus publish visible roots. `__xen_pcibk_publish_pci_roots()` shows the intended frontend view: only root buses for exported device trees, not every intermediate bridge.
