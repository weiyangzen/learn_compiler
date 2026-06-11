# Research: sources/bpf-next/drivers/acpi/internal.h

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/internal.h`
- Purpose: private ACPI core header for Linux ACPI infrastructure. It declares cross-file init hooks, helpers, private data structures, and feature-gated stubs.
- Important symbols/config: large set of subsystem init prototypes; `struct acpi_ec` and `enum acpi_ec_event_state`; EC public-private bridge APIs; compile-time fallback stubs for many configs; `ACPI_STA_DEFAULT`.
- Dependencies: broad kernel ACPI internals, IDA, PM, PCI, dock, debugfs, MIPI, watchdog, sleep, power resources.
- Integration role: shared contract tying together the ACPI core directory; `ec.c`, `ec_sys.c`, `glue.c`, `mipi-disco-img.c`, `ioapic.c`, and others depend on these declarations.
- Risks: because it is internal-only and wide in scope, structure changes here have high blast radius. `struct acpi_ec` in particular is tightly coupled to `ec.c` locking/workflow assumptions.
- Study notes: use this header as the map of subsystem boundaries and optional build-time feature surfaces inside `drivers/acpi/`.
