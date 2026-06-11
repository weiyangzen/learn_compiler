# Research: sources/bpf-next/drivers/edac/edac_pci.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/edac_pci.c`
- Purpose: EDAC PCI controller core implementation: allocation, global registration, polling work, and generic parity controller creation.
- Important symbols: `edac_pci_alloc_ctl_info()`, `edac_pci_add_device()`, `edac_pci_del_device()`, `edac_pci_workq_function()`, `edac_pci_create_generic_ctl()`, global `edac_pci_list`, `edac_pci_ctls_mutex`, `pci_indexes`.
- Dependencies: sysfs hooks from `edac_pci_sysfs.c`, workqueue helpers from `edac_module.h`, global op-state constants from EDAC core.
- Integration role: maintains the global list of registered PCI EDAC controllers, sets up poll-vs-interrupt mode, and provides the generic parity checker used by chipset drivers that want PCI parity monitoring.
- Risks: `edac_pci_free_ctl_info()` only calls `edac_pci_remove_sysfs()` and relies on kobject release to free memory; misuse outside the expected lifecycle could leak or double-remove. Generic controller indexing uses a plain static `edac_pci_idx`, unlike `edac_pci_alloc_index()` which is atomic.
- Study notes: list removal uses RCU plus `synchronize_rcu()` because NMI-side traversals are expected elsewhere; that choice explains the otherwise heavy removal path.
