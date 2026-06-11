# Research: sources/bpf-next/drivers/acpi/acpica/evrgnini.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evrgnini.c`
- Purpose: address-space-specific region setup routines and late region initialization by locating the correct handler in ancestor scopes.
- Important symbols: setup helpers for system memory, I/O, PCI config, PCI BAR, CMOS, data table, default space; `acpi_ev_is_pci_root_bridge`; `acpi_ev_initialize_region`.
- Dependencies: region/handler objects, namespace ancestry, HID/CID and numeric object evaluation (`_ADR`, `_SEG`, `_BBN`), PCI ID derivation, OS memory map/unmap for system memory regions.
- Integration role: provides the handler-specific activation/deactivation callbacks consumed by `evregion.c`, and initializes a new region by finding an inherited handler and then running `_REG(CONNECT)`.
- Risks: PCI config setup is complex and may install a root-bridge handler on demand if the current handler is still rooted at `acpi_gbl_root_node`. Region initialization behavior intentionally differs between table load and method execution for compatibility, as noted in the file comment. Memory-region deactivate must tear down all mappings in the saved linked list.
- Study notes: `acpi_ev_initialize_region` does not fail when no handler exists; that is a deliberate deferred-binding model because many regions are created before handlers are installed.
