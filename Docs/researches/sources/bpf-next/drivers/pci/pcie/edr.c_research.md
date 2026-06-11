# Research: sources/bpf-next/drivers/pci/pcie/edr.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/edr.c`
- ACPI EDR glue for firmware-signaled disconnect recovery. It registers an ACPI notify handler, optionally enables firmware DPC support through `_DSM`, locates the actual DPC port, runs Linux recovery, and reports success/failure back via `_OST`.
- Key symbols: `acpi_enable_dpc()`, `acpi_dpc_port_get()`, `acpi_send_edr_status()`, and the main notifier `edr_handle_event()`.
- Dependencies/integration: depends on ACPI companion objects, PCI firmware `_DSM`/`_OST` methods, DPC capability presence, and reuses `dpc_process_error()`, `dpc_reset_link()`, and `pcie_do_recovery()`.
- Risk/study notes: firmware contract handling is defensive because `_DSM` may be absent, return wrong types, or fail locate-port requests. Recovery is always run on the frozen path because the link is already down.
