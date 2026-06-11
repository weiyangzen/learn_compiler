# Research: sources/bpf-next/include/acpi/acpiosxf.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpiosxf.h`
- Purpose: declares the OS Services Layer contract that an OSPM/Linux port must implement for ACPICA to run.
- Important symbols: `acpi_execute_type`, fatal-signal struct `acpi_signal_fatal_info`, and a broad API set for initialization, table override, locks/semaphores/mutexes, allocation/mapping, caches, interrupts, scheduling, port/memory/PCI I/O, timers, debug I/O, tracing, and directory walking.
- Dependencies/integration: includes `platform/acenv.h` and `actypes.h`; ACPICA core calls into these functions instead of touching OS primitives directly, making this the key ABI between generic ACPICA and the host OS layer.
- Risks/study notes: many prototypes can be replaced by alternate ones via `ACPI_USE_ALTERNATE_PROTOTYPE_*`, so ports may intentionally diverge; raw-lock helpers default to regular locks if not overridden; this header is essential for understanding what the OS must supply versus what ACPICA itself implements.
