# Research: sources/bpf-next/drivers/bcma/main.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/main.c`
Purpose: bus core for BCMA device discovery, registration, driver matching, lifecycle, and PM orchestration.

Important symbols/configuration: defines `bcma_bus_type`, per-core sysfs attrs, `bcma_find_core_unit`, `bcma_wait_value`, `bcma_prepare_core`, `bcma_init_bus`, `bcma_bus_register`, `bcma_bus_unregister`, `bcma_bus_early_register`, PM hooks, and BCMA driver registration wrappers.

Dependencies/integration: coordinates `scan.c`, `sprom.c`, chipcommon/MIPS/PCIe init helpers, GPIO/watchdog registration, OF IRQ parsing, and host backends from `host_pci.c`/`host_soc.c`.

Risks: registration order is critical: scan, early chipcommon, early PCIe, early flash-capable cores, SPROM, then full core init; `bcma_unregister_cores` mutates the core list in two passes, so misuse elsewhere would be dangerous; resume only explicitly reinitializes chipcommon before child-driver resumes.

Study notes: the file separates “internally handled” cores from child devices exposed on the BCMA bus. PCI and SoC hosts get different IRQ routing behavior in `bcma_core_irq`.
