# Research: sources/bpf-next/drivers/ras/amd/atl/Kconfig

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/Kconfig`
- Purpose: Kconfig for AMD Address Translation Library.
- Important symbols/configuration: `AMD_ATL` is tristate and depends on `AMD_NB`, `X86_64`, `RAS`, `AMD_NODE`, and `MEMORY_FAILURE`; `AMD_ATL_PRM` auto-enables when `AMD_ATL && ACPI_PRMT`.
- Dependencies: tightly scoped to AMD Zen/Data Fabric capable platforms and memory-failure handling.
- Integration role: gates the ATL decoder library and optional PRM-backed path.
- Risks: none at source level; config dependencies make it clear this code is architecture- and feature-specific.
- Study notes: `AMD_ATL_PRM` being `def_bool y` shows PRM support is treated as an add-on capability rather than a separate user choice.
