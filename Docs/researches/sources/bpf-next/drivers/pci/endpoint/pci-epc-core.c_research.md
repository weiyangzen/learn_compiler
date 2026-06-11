# Research: sources/bpf-next/drivers/pci/endpoint/pci-epc-core.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/pci-epc-core.c`
- Purpose: core EPC library exposing controller lookup, feature queries, BAR programming, address mapping, interrupt APIs, EPF attach/detach, and lifecycle/event notifications.
- Important symbols/config: wrappers like `pci_epc_get_features()`, `pci_epc_set_bar()`, `pci_epc_map_addr()`, `pci_epc_mem_map()`, `pci_epc_set_msi()/set_msix()`, `pci_epc_add_epf()/remove_epf()`, and notification hooks `pci_epc_linkup()`, `pci_epc_init_notify()`, `pci_epc_deinit_notify()`.
- Dependencies/integration: all hardware actions delegate through `epc->ops` under `epc->lock`; configfs registration/removal is tied into `__pci_epc_create()`/`pci_epc_destroy()`; memory mapping helpers pair with the allocator in `pci-epc-mem.c`.
- Risks/study notes: `pci_epc_get_next_free_bar()` returns `BAR_0` when `epc_features` is NULL, which can mask missing-feature errors in callers; BAR validation is strict around size/power-of-two/fixed-vs-resizable/subrange capability, so many EPF bind failures originate here; function numbering is limited by both `BITS_PER_LONG` and `epc->max_functions`.
