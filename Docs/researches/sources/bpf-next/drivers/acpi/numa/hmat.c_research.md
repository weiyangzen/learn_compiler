# Research: sources/bpf-next/drivers/acpi/numa/hmat.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/numa/hmat.c`
- Purpose: parses HMAT and related SRAT records to model heterogeneous memory performance, caches, initiator/target relationships, generic-port coordinates, and hmem registrations.
- Important symbols/config: globals `targets`, `initiators`, `localities`, `target_lock`; exported helpers `hmat_get_extended_linear_cache_size()` and `acpi_get_genport_coordinates()`; central flow is `hmat_init()` plus locality/cache/proximity parsers and registration helpers.
- Dependencies/integration, risks, study notes: integrates ACPI HMAT/SRAT parsing with node perf attributes, memory tiers, hmem/devdax, hotplug notifiers, and CXL-facing exports; risk areas are revision-sensitive unit normalization, silent ignore of malformed/partial subtables, and global mutable topology state that survives for notifiers.
