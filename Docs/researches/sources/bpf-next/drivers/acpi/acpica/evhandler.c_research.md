# Research: sources/bpf-next/drivers/acpi/acpica/evhandler.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evhandler.c`
- Purpose: address-space handler installation and region-to-handler attachment across the namespace.
- Important symbols: `acpi_gbl_default_address_spaces`, `acpi_ev_install_region_handlers`, `acpi_ev_has_default_handler`, static `acpi_ev_install_handler`, `acpi_ev_find_region_handler`, `acpi_ev_install_space_handler`.
- Configuration: `ACPI_DEFAULT_HANDLER` expands to built-in handlers/setups for system memory, system I/O, PCI config, CMOS, PCI BAR target, and data table spaces depending on compile-time support.
- Dependencies: namespace walking, node/object attachment, handler object allocation, region attach/detach helpers, and interpreter/handler implementations from `acinterp`/event code.
- Integration role: installs per-device or root-level handler objects, then walks the subtree to bind matching `Region` objects unless a nearer device already owns a handler for that space.
- Risks: handler scoping is branch-sensitive; `AE_CTRL_DEPTH` from the walk callback intentionally prunes subtrees when a closer handler exists. Installing on nodes with no attached object creates synthetic internal objects, so object typing for `ACPI_TYPE_ANY` nodes matters.
- Study notes: default handlers are installed at the root early, but the same mechanism also supports device-local handlers that override inherited coverage.
