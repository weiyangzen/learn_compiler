# Research: sources/bpf-next/drivers/acpi/numa/srat.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/numa/srat.c`
- Purpose: ACPI NUMA core that maps proximity domains to Linux nodes, parses SRAT memory/CPU/generic-initiator affinities, applies SLIT distances, and synthesizes nodes for CXL CFMWS ranges when needed.
- Important symbols/config: mapping tables `pxm_to_node_map` / `node_to_pxm_map`, APIs `pxm_to_node()`, `node_to_pxm()`, `acpi_map_pxm_to_node()`, `acpi_numa_init()`, `acpi_get_node()`, `acpi_node_backed_by_real_pxm()`, and weak arch hooks for processor-affinity handling.
- Dependencies/integration, risks, study notes: ties ACPI tables to memblock/NUMA core and optional CXL CEDT parsing; malformed SRAT memory entries can globally disable SRAT use, fake PXMs are created for uncovered CFMWS windows, and revision-specific PXM truncation (`<= 1`) is an important compatibility detail.
