# Research: sources/bpf-next/arch/x86/mm/srat.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/srat.c`
Purpose: ACPI SRAT-based NUMA topology initialization for x86, mapping SRAT CPU affinity entries to NUMA nodes.

Important symbols/configuration:
- `acpi_numa_x2apic_affinity_init()`: handles `acpi_srat_x2apic_cpu_affinity`.
- `acpi_numa_processor_affinity_init()`: handles legacy LAPIC/SAPIC CPU affinity entries.
- `x86_acpi_numa_init()`: wrapper around `acpi_numa_init()` that returns `-EINVAL` if SRAT is disabled.

Dependencies:
- ACPI SRAT parsing infrastructure, node mapping helpers, APIC ID validation, UV system type logic.
- Node bitmaps `numa_nodes_parsed` and `numa_phys_nodes_parsed`.

Integration role:
- Early NUMA discovery path establishing CPU-to-node associations from firmware tables.

Risks:
- Strict structure-length checks reject malformed SRAT entries.
- APIC IDs beyond `MAX_LOCAL_APIC` are skipped rather than truncated.
- Proximity domain handling differs by SRAT revision for legacy CPU affinity entries.

Study notes:
- Memory affinity handling is not in this file; this file covers CPU affinity callbacks and the top-level init wrapper only.
