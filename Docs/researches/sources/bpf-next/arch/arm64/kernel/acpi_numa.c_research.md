# Research: sources/bpf-next/arch/arm64/kernel/acpi_numa.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/acpi_numa.c`
Purpose: parses ACPI SRAT GICC affinity to build CPU-to-node mappings for arm64 NUMA.

Important symbols/configuration: `acpi_early_node_map[]`, `acpi_numa_get_nid()`, `acpi_parse_gicc_pxm()`, `acpi_map_cpus_to_nodes()`, `acpi_numa_gicc_affinity_init()`.

Dependencies/integration: uses SRAT parsing, `get_cpu_for_acpi_id()`, PXM-to-node mapping, and NUMA node bitmaps.

Risks/study notes: code tolerates SRAT entries for non-possible CPUs by skipping them. Header-length validation in `acpi_numa_gicc_affinity_init()` is the main hard failure path.
