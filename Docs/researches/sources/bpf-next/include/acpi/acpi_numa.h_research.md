# Research: sources/bpf-next/include/acpi/acpi_numa.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpi_numa.h`
- Purpose: small Linux ACPI NUMA/HMAT interface header for PXM<->node mapping and table disabling hooks.
- Important symbols: `MAX_PXM_DOMAINS`, mapping helpers `pxm_to_node`, `node_to_pxm`, `acpi_map_pxm_to_node`, status/control `acpi_srat_revision`, `disable_srat`, `fix_pxm_node_maps`, plus `disable_hmat`.
- Dependencies/integration: exposed only when `CONFIG_ACPI_NUMA` / `CONFIG_ACPI_HMAT` are enabled; bridges ACPI SRAT/HMAT parsing to Linux NUMA topology.
- Risks/study notes: stubbed non-NUMA fallbacks mostly return `0`, which is a real node ID, so callers must know whether NUMA support is compiled in; `MAX_PXM_DOMAINS` changes with `MAX_NUMNODES`, affecting bitmap sizing.
